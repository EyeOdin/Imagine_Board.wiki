Imagine Board displays and organizes images to inspire the artists imagination. It has three main modes [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference). It acts as bridge between Krita and the locations images reside, and just like a bridge the connection can go both ways.

# Default State
On boot the plugin will not display anything because it is not connected to anything so it will look empty.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_preview.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_grid.png?raw=true)
![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_boot_reference.png?raw=true)

<br/>

# User Interface
* **Progress Bar** : Display operation progress
* **Index Slider** : Slider position for list image index ( Preview and Grid )
* **Mode Index** : Select mode between [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference).
* **Mode Icons** : Quick options available to a given mode
* **Search** : Filter results with positive keywords and those after "not" will be negative keywords ( Preview and Grid )
* **Index Number** : Index number for list image index ( Preview and Grid )
* **Screen** : When in Full screen mode it reverts back to normal ( Full screen is action only )
* **Settings** : Open Settings

<br/>

# Settings Tabs
Various options that affect Imagine Board itself or to files around.

* **[Display](https://github.com/EyeOdin/imagine_board/wiki/Tab-Display)** : Options for display
* **[Sync](https://github.com/EyeOdin/imagine_board/wiki/Tab-Sync)** : Active folder and files in sync
* **[Information](https://github.com/EyeOdin/imagine_board/wiki/Tab-Information)** : Active document XML information
* **[Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function)** : Batch file management operations on Folders and Files

<br/>

## Color Picker Notes
When color picking Imagine Board will send the color directly to Pigment.O for color management. However if Pigment.O is not present on the system it will be marked with "Pick Color [RGB]" and it will only work with RGB color space.

<br/>

# Supported File Formats
kra, krz, ora, bmp, gif (preview), jpg, jpeg, png, pbm, pgm, ppm, xbm, xpm, tiff, psd, webp (preview), svg, svgz, zip (preview)