# Panel
Preview mode is the Imagine Board main mode and it aims to display the image with the best resolution possible and readability. Preview mode is interchangeable with [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) mode as both display the same list at the same time. Preview is able to display animated image files.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_001.png?raw=true)

# Display Interaction
* **LMB x1** : Display filename
* **LMB x2** : Change to Grid mode
* **SHIFT + LMB (drag)** : Camera Pan
* **SHIFT + RMB (drag)** : Camera Zoom
* **CTRL + LMB** : Pagination Single, tap on the top or bottom edge
* **CTRL + LMB (drag)** : Pagination Stylus, press on center and drag horizontal or vertical (before drag does Camera Reset)
* **CTRL + SHIFT + LMB (drag)** : Pagination Compressed, with a compressed file open drag horizontal or vertical
* **ALT + LMB (drag)** : Drag and drop file.
* **MMB (drag)** : Camera Pan, press and drag
* **WHEEL** : Pagination Single
* **SHIFT + WHEEL** : Camera Zoom
* **(CTRL or CTRL+SHIFT) + WHEEL** : Pagination Single inside a compressed file
* **SHORTCUTS** : Pagination Single (on compressed files will paginate but not exit the file)

<br/>

# Context Menu
Right click on the panel to access the following options

> Requires non compressed files
> * **Function>>** : Run active function on current image
> * **Pin Reference** : Pin current image to reference mode and is affected by clip

* **File Location** : Open file location inside the operating system
* **Random Index** : Select a random image from the current list
* **Copy** : Copy the "File Name", "Path Directory" or "Path Full" string to the clipboard

> Requires Pigment.O for Color management
> * **Pick Color** : Toggle on for LMB press to pick colors from the image

> Requires a static image
> * **View Grayscale** : Toggle on for a grayscale display
> * **Flip Horizontal** : Toggle on to mirror the image horizontally
> * **Flip Vertical** : Toggle on to mirror the image vertically
> * **Clip Image** : Creates a section to clip when using "Insert Layer", "Insert Reference" or "Pin Reference"
> * **Rotate Image** : Rotates a images and saves right after to disk

> Requires a animated image
> * **Export Current Frame** : The frame currently in display will be exported and saved next to the source file
> * **Export All Frames** : All frames will be exported and saved next to the source file

> Requires non compressed files
> * **New Document** : Opens image as a new document
> > Requires a active document
> > * **Insert Layer** : Inserts image as a new layer on canvas and is affected by clip
> > * **Insert Reference** : Inserts image as a new reference on canvas and is affected by clip

## Color Picker Notes
When color picking Imagine Board will send the color to Pigment.O for color management and application. However if Pigment.O is not present on the system it will be marked with "Pick Color [OFF]" and it will only work within the RGB color space which is enough for basic usage.

<br/>

# Batch Function>>
Drag and drop a selection of files or even a folder into the panel to apply the active function to that selection regardless of source. A triangle is displayed when a drop is detected. Read [Function>>](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function) for more information.

<br/>

# Compressed Interface
When a compressed file is selected a small compressed user interface pops up after a file check for images
* **Compressed Number** : Current compressed image index on the list
* **Compressed Slider** : Move handle to select a compressed image from the list

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_comp_01.png?raw=true)

<br/>

# Animation Interface
When a image with animation is selected a small animation user interface pops up
* **Frame Display** : Displays current and total amount of frames
* **Frame Back** : When paused goes one frame back
* **Play/Pause** : Plays and pauses the animation
* **Frame Forward** : When paused goes one frame forward

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_anim_01.png?raw=true)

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
