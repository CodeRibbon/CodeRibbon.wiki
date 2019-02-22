### Keyboard Shortcuts for CodeRibbon

 * Toggle zoom in/out of focus on Patch
 * Move ribbon in 4 cardinal directions
   - Vim keybinds option (thinking Ctrl-Shift-Space HJKL for move patch, Ctrl-Space HJKL for focus)
   - Ofc. arrow keys first

### Keyboard Shortcuts that need Overriding

 * Ctrl-N
   - will be overriden using Patch onDidAddItem(), reParenting the new Item to bestNextPatch()
 * Ctrl-W
   - Needs conflict resolution (e.x. Ctrl-W is bound to backwards-delete-word in most linuxish)