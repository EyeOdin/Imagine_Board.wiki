# Panel
Grid mode aims to display a set of images in grid fashion. Grid mode is interchangeable with [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview) mode as both display the same list at the same time.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_002.png?raw=true)

# Display Interaction
* **LMB x1** : Display filename
* **LMB x2** : Change to Preview Mode
* **CTRL + LMB** : Pagination Single, tap on the top or bottom edge
* **CTRL + LMB** : Pagination Stylus, tap on center and drag vertically
* **ALT + LMB** : Drag and drop file
* **WHEEL** : Pagination Single
* **SHORTCUTS** : Pagination Single

<br/>

# Context Menu
Right click on the panel to access the following options

> Requires non compressed files
> * **Function>>** : Run active function on current image
> * **Pin Reference** : Pin current image to reference mode and is affected by clip

* **File Location** : Open file location inside the operating system
* **New Document** : Opens image as a new document

> Requires Pigment.O for Color management
> * **Pick Color** : Toggle on for LMB press to pick colors from the image

> Requires a active document
> * **Insert Layer** : Inserts image as a new layer on canvas
> * **Insert Reference** : Inserts image as a new reference on canvas

<br/>

# Batch Function>>
Drag and drop a selection of files or even a folder into the panel to apply the active function to that selection regardless of source. A triangle is displayed when a drop is detected. Read [Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function) for more information.

<br/>

# Mode Icons
Grid mode options
* **Folder** : LMB click to select the folder or RMB click to move up or down the folder tree
* **Thumbnail Cache** : Run thread to pre-cache thumbnails on the list to allow faster browsing

<br/>

# Settings
User adjusted options
* **Thumbnail Fit Ratio** : Fit the whole image inside the available thumbnail space
* **Thumbnail Smooth Scale** : Smooth scaling method when displaying thumbnails and it is also a slower to calculate
* **Size U** : Horizontal grid divisions
* **Size V** : Vertical grid divisions
* **Cache Load** : When a index change is made how many images to each side of the grid will it load
* **Cache Clean** : When a index change is made how many images to each side of the grid will it consider before cleaning them from memory
* **Thread Images** : When "thumbnail Cache" button is activated, how many images will be requested to cache to each side of the grid

<br/>