Imagine Board displays and organizes images to inspire the artists imagination. It has three main modes [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference). It acts as bridge between Krita and the locations images reside, and just like a bridge the connection can go both ways.

# Default State
On boot the plugin will not display anything because it is not connected to anything so it will look empty.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_preview.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_grid.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_reference.png?raw=true)

<br/>

# User Interface
* **Progress Bar** : Cache thread progress
* **Index Slider** : Move handle to select a image from the active list (Preview and Grid)
* **Mode Index** : Select mode between [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference).
* **Mode Icons** : Options available to a given mode
* **Search** : Filter results by using keywords and those after "not" will exclude from the results (preview and grid)
* **Index Number** : Current image index on the list (Preview and Grid)
* **Screen** : When in Full screen mode it reverts back to normal. Full screen is only available through action (shortcuts).
* **Settings** : Open Settings

<br/>

# Settings Tabs
Various options that affect Imagine Board itself or to files around.

* **[Display](https://github.com/EyeOdin/imagine_board/wiki/Tab-Display)** : Options on how to display images
* **[Sync](https://github.com/EyeOdin/imagine_board/wiki/Tab-Sync)** : Active Folder and Files being synced with have descriptive state icon
* **[Information](https://github.com/EyeOdin/imagine_board/wiki/Tab-Information)** : Active document XML information
* **[Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function)** : Batch file management operations on Folders and Files

<br/>

## Color Picker Notes
When color picking Imagine Board will send the color directly to Pigment.O for color management and application. However if Pigment.O is not present on the system it will be marked with "Pick Color [OFF]" and it will only work within the RGB color space which is enough for basic usage.

<br/>

# Supported File Formats
kra, krz, ora, bmp, gif (preview), jpg, jpeg, png, pbm, pgm, ppm, xbm, xpm, tiff, psd, webp (preview), svg, svgz, zip (preview)