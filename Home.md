Imagine Board displays and organizes images to inspire the artists imagination. It has three main modes [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference). It acts as bridge between Krita and the images in the drive.

# Default State
On boot the plugin will not display anything because it is not connected so it will look empty.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_preview.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_grid.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_reference.png?raw=true)

<br/>

# User Interface
* **Progress Bar** : Display progress for any process
* **Index Slider** : Slider position for list image index ( Preview and Grid )
* **Mode Index** : Select mode between [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference).
* **Mode Icons** : Quick options available for the given mode
* **Search** : Filter results with positive keywords and those after "not" will be negative keywords ( Preview and Grid )
* **Index Number** : Number position for list image index ( Preview and Grid )
* **Screen** : When in Full screen mode it reverts back to normal ( Full screen is action only )
* **Settings** : Open Settings

<br/>

# Settings Tabs
Various options that affect Imagine Board.

* **[Display](https://github.com/EyeOdin/imagine_board/wiki/Tab-Display)** : Mode and system options
* **[Sync](https://github.com/EyeOdin/imagine_board/wiki/Tab-Sync)** : Active folder and files in sync
* **[Information](https://github.com/EyeOdin/imagine_board/wiki/Tab-Information)** : Active document XML information
* **[Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function)** : Batch file management operations for Folders and Files

<br/>

## Color Picker Notes
When color picking Imagine Board will send the color directly to Pigment.O for color management. However if Pigment.O is not present on the system it will be marked with "Pick Color [RGB]" as it will only work with the RGB color space.

<br/>

# Supported File Formats
kra, krz, ora, bmp, gif (preview), jpg, jpeg, png, pbm, pgm, ppm, xbm, xpm, tiff, jfif, psd, webp (preview), svg, svgz, zip (preview)