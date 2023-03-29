# Panel
Preview mode is the Imagine Board main mode and it aims to display the image with the best resolution possible and readability. Preview mode is interchangeable with [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) mode as both display the same list at the same time. Preview is able to display Compressed and Animated files ( not video ).

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_001.png?raw=true)

# Display Interaction
* **LMB x1** : Display file `name.extension`
* **LMB x2** : Change to Grid mode
* **SHIFT + LMB ( drag )** : Camera Pan
* **SHIFT + RMB ( drag )** : Camera Zoom
* **CTRL + LMB** : Pagination image index ( tap on the top or bottom edge )
* **CTRL + LMB ( drag )** : Pagination stylus image index ( press on center and drag horizontal or vertical ) ( tap for Camera Reset )
* **CTRL + SHIFT + LMB ( drag )** : Pagination compressed image index ( press and drag horizontal or vertical ) ( compressed file )
* **ALT + LMB ( drag )** : Drag and drop file
* **MMB ( drag )** : Camera Pan
* **WHEEL** : Pagination image index
* **SHIFT + WHEEL** : Camera Zoom
* **( CTRL or CTRL+SHIFT ) + WHEEL** : Pagination image index ( compressed file )
* **SHORTCUTS** : Pagination image index ( with compressed file will paginate compressed only )

<br/>

# Context Menu
Right click on the panel to access the following options

> Requires non compressed file
> * **Function>>** : Run active function on current image
> * **Pin Reference** : Pin current image to reference mode ( affected by clip )

* **File Location** : Open file location inside the operating system
* **Random Index** : Select a random image index from the current list
* **Copy** : Copy the "File Name", "Path Directory" or "Path Full" string to the clipboard

> Requires Pigment.O
> * **Pick Color** : Toggle on for LMB press to pick colors from the widget
> * **Analyze Color** : Send image path to Pigment.O for analysis

> Requires a static image
> * **View Grayscale** : Toggle on for a grayscale display
> * **Flip Horizontal** : Toggle on to mirror the image horizontally
> * **Flip Vertical** : Toggle on to mirror the image vertically
> * **Clip Image** : Creates a section to clip when using "Insert Layer", "Insert Reference" or "Pin Reference"
> * **Rotate Image** : Rotates a image ( optional save after )

> Requires a animated image
> * **Export Current Frame** : The frame currently in display will be exported and saved next to the source file
> * **Export All Frames** : All frames will be exported and saved next to the source file

> Requires non compressed file
> * **New Document** : Opens image as a new document
> > Requires a active document
> > * **Insert Layer** : Inserts image as a new layer on canvas ( affected by clip )
> > * **Insert Reference** : Inserts image as a new reference on canvas ( affected by clip )

<br/>

# Batch Function>>
Drag and drop a selection of folders and or files into the panel to apply the active Function>> to that selection regardless of source. A triangle is displayed when a drop is detected. Read [Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function) for more information.

<br/>

# Compressed Interface
When a compressed file is selected, a compressed UI is displayed during the file check

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_comp_01.png?raw=true)

* **Compressed Number** : Index number for compressed image index
* **Compressed Slider** : Slider position for compressed image index


<br/>

# Animation Interface
When a animation file is selected, a animation UI is displayed

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_anim_01.png?raw=true)

* **Frame Display** : Displays current and total amount of frames
* **Frame Back** : When paused goes one frame back ( can pause )
* **Play/Pause** : Toggles between play and pause state
* **Frame Forward** : When paused goes one frame forward ( can pause )

<br/>

# Mode Icons
Preview mode options
* **Folder** : LMB click to select the folder or RMB click to move up or down the folder tree
* **Slide Show** : Creates a slideshow using the files on list

<br/>

# Settings
User adjusted options
* **Slideshow Method** : "Linear" uses the list order, while "Random" creates a random order with no repetition
* **Slideshow Interval** : Time spend on each image measured in hh:mm:ss

<br/>
