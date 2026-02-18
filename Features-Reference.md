# Features Reference

A complete breakdown of every feature in the Project Point Tracker.

---

## Board Window

| Feature | Description |
|---------|-------------|
| **Toolbar button** | Hammer icon in Token Controls. Toggles the board open/closed. |
| **Resizable window** | Drag edges or corners to resize. Position and size persist during the session. |
| **Drag-and-drop zone** | The entire board body accepts actor and item drops. Visual highlight appears on drag-over. |

---

## Hero Cards

Each hero on the board gets a card showing:

| Element | Description |
|---------|-------------|
| **Portrait** | 48×48 actor image |
| **Name** | Actor name |
| **Career line** | Career name + project point budget (remaining / total, with allocated count) |
| **Remove button (✕)** | Visible to GM and character owner. Removes the hero from the board. |
| **Project list** | All tracked projects for this hero |
| **New Project button** | Opens the custom project creation dialog |

---

## Projects

Each project card shows:

| Element | Description |
|---------|-------------|
| **Name** | Project item name |
| **Type badge** | Crafting (green), Research (blue), or Other (grey) |
| **Remove button (🗑️)** | Deletes the project from the board AND the actor |
| **Progress bar** | Visual fill representing points/goal percentage |
| **Progress label** | `X / Y (Z%)` numeric display |
| **Source** | Reference text (e.g. book page) if set |
| **Prerequisites** | Requirement text if set |

### Project Actions

| Button | When visible | Description |
|--------|-------------|-------------|
| **Add Points** | Project not completed, user can edit | Opens Add Points dialog |
| **Roll** | Project not completed, user can edit | Triggers system roll or opens Add Points with "roll" pre-selected |
| **Complete** | Progress ≥ 100%, not yet completed | Marks project as permanently complete |
| **Ledger (N)** | Always | Opens the point ledger dialog. N = entry count |

---

## Add Points Dialog

Opens when clicking "Add Points" or "Roll" (fallback).

| Field | Description |
|-------|-------------|
| **Source** | Dropdown: Career Points, Project Roll, Guide Studied, Follower Work, Traveling Artisan/Sage, Hero Collaboration, Project Event, Other/Director Award |
| **Points** | Positive number of points to add |
| **Notes** | Free-text note for context |

On submit:
1. Adds a ledger entry with timestamp, source, points, and notes
2. Saves board state
3. If "Sync points" is enabled, updates `system.points` on the project item

---

## New Project Dialog

Opens when clicking "New Project" on a hero card.

| Field | Description |
|-------|-------------|
| **Project Name** | Required. Display name for the project. |
| **Type** | Crafting, Research, or Other |
| **Point Goal** | Number of points to complete (default: 0) |
| **Source** | Optional reference text |
| **Prerequisites** | Optional requirements text |

On submit:
1. Creates a new project item on the actor with the specified fields
2. Adds it to the board tracker

---

## Point Ledger

Opens when clicking "Ledger (N)" on a project.

| Column | Description |
|--------|-------------|
| **Date** | Date the entry was added |
| **Source** | Source type label |
| **Points** | Points added |
| **Notes** | Entry notes |
| **Delete (🗑️)** | Removes the entry (GM and owner only) |

Shows a **total row** at the bottom with the sum of all entries and the project goal.

---

## Permissions Model

| Action | GM | Character Owner | Other Players |
|--------|----|-----------------|---------------|
| Add any hero to board | ✅ | — | — |
| Add own hero to board | ✅ | ✅ | — |
| Remove hero from board | ✅ | ✅ (own) | — |
| Add project to hero | ✅ | ✅ (own) | — |
| Remove project from hero | ✅ | ✅ (own) | — |
| Add points | ✅ | ✅ (own) | — |
| Roll for progress | ✅ | ✅ (own) | — |
| Complete project | ✅ | ✅ (own) | — |
| View ledger | ✅ | ✅ | ✅ |
| Delete ledger entry | ✅ | ✅ (own) | — |
| Change module settings | ✅ | — | — |

---

## Live Sync

- All board changes are broadcast via Foundry's socket system.
- When the GM makes a change, a `refreshBoard` message is sent to all clients.
- When a player makes a change, the state is sent to the GM for persistence, then the GM broadcasts a refresh.
- The `updateSetting` hook provides a safety-net re-render on all clients.
- An optimistic local cache ensures the acting user sees instant UI feedback.

**Requirement:** At least one GM must be online for player changes to persist.

---

## Module Settings

| Setting | Scope | Default | Description |
|---------|-------|---------|-------------|
| **Sync points to project items** | World | Enabled | When on, adding/deleting points updates `system.points` on the actor's project item |

---

## Data Storage

Board state is stored as a world-level Foundry setting (`ds-project-tracker.boardState`). Structure:

```
{
  version: 1,
  heroes: [
    {
      actorId: "...",
      careerPointsAllocated: 0,
      projects: [
        {
          itemId: "...",
          ledger: [
            {
              id: "...",
              timestamp: 1234567890,
              source: "career",
              points: 5,
              notes: "Starting allocation"
            }
          ],
          completed: false
        }
      ]
    }
  ]
}
```

This setting is read/written via the `BoardState.mjs` module. Players cannot write world settings directly — their changes are relayed through a GM socket connection.
