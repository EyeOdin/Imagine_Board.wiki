# Panel
Grid mode aims to display a set of images in grid fashion. Grid mode is interchangeable with [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview) mode as both display the same list at the same time.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_002.png?raw=true)

# Display Interaction
* **LMB x1** : Display file `name.extension`
* **LMB x2** : Change to Preview Mode
* **CTRL + LMB** : Pagination single line change ( tap on the top or bottom edge )
* **CTRL + LMB** : Pagination continuous line change ( tap on center and drag vertically )
* **ALT + LMB** : Drag and drop file
* **WHEEL** : Pagination single line change
* **SHORTCUTS** : Pagination single line change

<br/>

# Context Menu
Right click on the panel to access the following options

> Requires non compressed files
> * **Function>>** : Run active function on current image
> * **Pin Reference** : Pin current image to reference mode

* **File Location** : Open file location inside the operating system

> Requires Pigment.O
> * **Pick Color** : Toggle on for LMB press to pick colors from the widget
> * **Analyze Color** : Send image path to Pigment.O for analysis

* **New Document** : Opens image as a new document
> Requires a active document
> * **Insert Layer** : Inserts image as a new layer on canvas
> * **Insert Reference** : Inserts image as a new reference on canvas

<br/>

# Batch Function>>
Drag and drop a selection of folders and or files into the panel to apply the active Function>> to that selection regardless of source. A triangle is displayed when a drop is detected. Read [Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function) for more information.

<br/>

# Mode Icons
Grid mode options
* **Folder** : LMB click to select the folder or RMB click to move up or down the folder tree
* **Thumbnail Cache** : Run thread to pre-cache thumbnails on the list to allow faster browsing

<br/>

# Settings
User adjusted options
* **Thumbnail Fit Ratio** : Fit the whole image inside the available thumbnail space
* **Thumbnail Smooth Scale** : Smooth scaling method when displaying thumbnails ( slower )
* **Size U** : Number of horizontal grid divisions
* **Size V** : Number of vertical grid divisions
* **Cache Load** : When a index change is made LOAD images into cache that are up to X amount of images afar to each side of the display grid ( small numbers )
* **Cache Clean** : When a index change is made CLEAN images from cache that are further than X amount of images afar to each side of the display grid ( big numbers as ram allows )
* **Thread Images** : When activated LOAD images with a pre-cache request that are up to X amount of images afar to each side of the display grid ( big numbers as ram allows)

<br/>