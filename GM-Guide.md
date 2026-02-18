# GM Guide

As the Game Master, you have full control over every hero and project on the board — regardless of actor ownership.

## Managing Heroes

### Adding Heroes

Drag any hero actor from the **Actors Directory** onto the board. The actor's portrait, name, and career information will appear on a hero card.

If the actor already has project items, they are automatically imported onto the board.

### Removing Heroes

Click the **✕** button in the top-right corner of a hero card. You will be asked to confirm. Removing a hero deletes their entry from the board (projects and ledger history), but does **not** delete the actor or its items.

## Managing Projects

### Adding Projects

You have three ways to add projects:

1. **Drag and drop** a project item from the Items Directory or a Compendium onto a hero card.
2. **Click "New Project"** at the bottom of a hero card to create a custom project via dialog.
3. Projects on the actor are **auto-imported** when the hero is first added to the board.

### Removing Projects

Click the **trash icon** (🗑️) on a project's header. You will be asked to confirm. **This deletes the project item from the actor** and removes all ledger history from the board.

### Creating Custom Projects

Click **"New Project"** on a hero card. Fill in:

| Field | Description |
|-------|-------------|
| **Project Name** | Required. The display name for the project. |
| **Type** | Crafting, Research, or Other. Determines the badge color. |
| **Point Goal** | The number of points needed to complete the project. |
| **Source** | Optional. A reference to where the project comes from. |
| **Prerequisites** | Optional. Any requirements the hero must meet. |

The project item is created on the actor and tracked on the board simultaneously.

## Adding Points & Rolling

- **Add Points:** Click "Add Points" on any active project. Choose a source, enter points, and optionally add notes. Each entry is recorded in the project's ledger.
- **Roll:** Click "Roll" to trigger the system's native project roll (if available) or open the Add Points dialog pre-set to "Project Roll."

## Completing Projects

When a project reaches its point goal (100%), a **"Complete"** button appears. Clicking it marks the project as permanently complete.

## Point Ledger

Click **"Ledger (N)"** on any project to view the full history of point entries. Each entry shows:

- **Date** — when the entry was added
- **Source** — the type of point source
- **Points** — how many points were added
- **Notes** — any notes attached to the entry

You can **delete** individual ledger entries by clicking the trash icon on each row. If point sync is enabled, this will also update the project item's point total on the actor.

## Career Point Tracking

Each hero card shows their career's project point allocation:

```
Career Name   🪙 Remaining / Total PP (Allocated)
```

- **Total** = total career project points from the career item
- **Allocated** = sum of all "Career Points" source entries across all projects
- **Remaining** = Total − Allocated

This helps you see at a glance how many career points each hero has left to spend.

## Module Settings

Access via **Settings → Module Settings → Draw Steel: Project Point Tracker**:

| Setting | Description | Default |
|---------|-------------|---------|
| **Sync points to project items** | When enabled, adding or deleting points via the tracker also updates the `system.points` field on the project item on the actor. | ✅ Enabled |

## Live Sync

All changes made on the board are **instantly reflected** for every connected user. There is no need to close and reopen the board to see updates from other users.

Under the hood, changes are broadcast via Foundry's socket system. If a player makes a change, it is relayed to the GM's client for persistence (world settings require GM privileges), then broadcast back to all clients.

> **Note:** At least one GM must be connected and active for player changes to be saved. If no GM is online, players will see an error message.
