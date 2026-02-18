# FAQ & Troubleshooting

## Frequently Asked Questions

### Q: Can players see each other's projects?

**Yes.** The board is fully visible to all users. Everyone can see all hero cards, projects, progress bars, and ledger entries. However, only the GM and the character's owner can *edit* (add points, remove projects, etc.).

### Q: What happens if I remove a hero from the board?

The hero's card, all their projects, and all ledger history are removed **from the board only**. The actor and their items are not deleted from the game. You can re-add the hero later by dragging them onto the board again — their existing project items will be auto-imported.

### Q: What happens if I remove a project from the board?

The project is removed from the board **and** the project item is deleted from the character. Ledger history is permanently lost. You'll be asked to confirm before this happens.

### Q: Can I undo completing a project?

**No.** Completing a project is permanent. The project remains visible on the board with a "completed" visual style, but it cannot be reverted.

### Q: Does this module work with systems other than Draw Steel?

**No.** The module checks for the `draw-steel` system on startup and will not initialize if a different system is active.

### Q: Can I use this module for MCDM's older RPG frameworks?

This module is specifically designed for the Draw Steel system and its project item structure. It will not work with other systems.

---

## Troubleshooting

### The toolbar button doesn't appear

- Make sure the module is **enabled** in Settings → Manage Modules.
- Make sure you're using the **Draw Steel** system. The module won't load with other systems.
- Check the browser console (F12) for errors mentioning `ds-project-tracker`.

### Player changes aren't being saved

- At least one **GM must be online and active** for player changes to persist. Player changes are relayed through the GM's client because world settings require GM privileges.
- If you see "No GM is online — changes cannot be saved," wait for a GM to connect.

### The board looks stale or out of date

- Changes should sync automatically via sockets. If the board seems stuck, close and reopen it (click the toolbar button twice).
- Check the browser console for socket errors.

### "Only PC (hero) actors can be added to the project board"

You tried to drag a non-hero actor (e.g. NPC, monster) onto the board. Only actors with type `hero` are supported.

### "You can only add your own characters to the board"

As a player, you can only add actors you have ownership permissions for. Ask the GM to grant you ownership of your character if needed.

### Points aren't syncing to the character sheet

- Check **Settings → Module Settings → Draw Steel: Project Point Tracker** and make sure "Sync points to project items" is enabled.
- If points were added before enabling sync, they won't retroactively update. Add a new entry to trigger a sync.

### Deleted projects keep reappearing

This was fixed in v0.2.3+. Make sure you're running the latest version. Removing a project now also deletes the project item from the actor.

---

## Getting Help

If you encounter a bug or have a feature request, please open an issue on the [GitHub Issues page](https://github.com/bruceamoser/draw-steel-downtime-project-tracker/issues).
