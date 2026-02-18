# Getting Started

This guide walks you through using the Project Point Tracker for the first time.

## Opening the Board

The Project Tracker adds a **hammer icon** (🔨) to the **Token Controls** toolbar on the left side of the screen. Click it to open the board. Click again to close it.

> Both GMs and players see this button. Everyone shares the same board.

## Adding Heroes to the Board

### As a GM

**Drag and drop** a hero actor from the **Actors Directory** (right sidebar) onto the project board window. The hero will appear as a card on the board.

- Only actors with type `hero` can be added.
- Any project items already on the character are automatically imported to the board.

### As a Player

Players will see an **"Add [Character Name]"** button at the top of the board for each hero they own that isn't already listed. Click it to add your character.

- Players can only add characters they own.
- Projects already on the character are auto-imported.

## Adding Projects

### Option 1: Drag and Drop (GM or Player)

Drag a project item from the **Items Directory** or from a **Compendium** and drop it onto a hero's card on the board.

- If the project item isn't already on the character, it will be created on the actor automatically.
- Players can only drop projects onto their own characters.

### Option 2: New Project Button

Each hero card has a **"New Project"** button at the bottom. Click it to open a dialog where you can create a brand-new project with:

- **Name** — the project's display name
- **Type** — Crafting, Research, or Other
- **Point Goal** — how many points to complete the project
- **Source** — where the project comes from (e.g. "Player's Guide p.123")
- **Prerequisites** — any requirements

This creates the project item on the character and adds it to the board in one step.

## Adding Points

Click the **"Add Points"** button on any active project to open the point entry dialog. Select the source type, enter the number of points, and optionally add a note. Sources include:

| Source | Description |
|--------|-------------|
| Career Points | Points from the hero's career allocation |
| Project Roll | Points earned from a downtime project roll |
| Guide Studied | Points from studying a guide |
| Follower Work | Points from a follower working on the project |
| Traveling Artisan/Sage | Points from an artisan or sage perk |
| Hero Collaboration | Points from another hero helping |
| Project Event | Points from a project event |
| Other / Director Award | Any other source |

## Rolling for Progress

Click the **"Roll"** button on a project. If the Draw Steel system supports the project's native `rollPrompt()` method, it will use that. Otherwise, it opens the Add Points dialog pre-set to the "Project Roll" source.

## Completing a Project

When a project reaches 100% progress, a **"Complete"** button appears. Clicking it marks the project as complete (this cannot be undone). Completed projects remain visible on the board with a completed visual style.

## Next Steps

- **GMs:** See the [GM Guide](GM-Guide) for full management capabilities.
- **Players:** See the [Player Guide](Player-Guide) for what you can do with your characters.
