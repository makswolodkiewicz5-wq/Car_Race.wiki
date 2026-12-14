# Visual Modding (`assets/`)

You can customize the visuals of **Car_Race** by editing or replacing `.png` files inside the `assets/` folder without modifying the source code.

## Before You Start
1. **Back up the original files:** Copy the original `.png` file (or the entire `assets/` folder) outside the game folder before making edits.
2. **Keep the exact filename and path:** Save your edited `.png` under the same filename and inside the same subfolder as the original asset.
3. **Preserve transparency:** Keep the alpha channel (transparent background) on sprites, cars, road elements, and UI graphics that use it.

## Rules & Practical Tips
* **Use real `.png` files:** Make sure your image is actually saved as a PNG file rather than renaming another file type to `.png`.
* **Match dimensions and proportions:** Keep sprite and tile sizes consistent with the original assets so rendering, alignment, and OpenGL textures behave predictably.
* **Test one change at a time:** Swapping a few files per test makes it much easier to spot which graphic caused a visual glitch or loading error.

## Troubleshooting
* **Game fails to start or throws an asset error:** Check that the filename matches the original case and spelling, and confirm the `.png` file is not corrupted.
* **Graphics look broken or cut off:** Restore the original `.png` from your backup and check image dimensions and transparency.
* **Original files are not restored automatically:** `Car_Race.exe` reads files from `assets/` and does not overwrite your modified images on launch—keep your own backup copy if you want to revert easily.