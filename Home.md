# Introduction

Imagine Board displays and organizes images to inspire the imagination.

<br/>
<br/>

# Interface Installed

After instalation the docker will present itself empty. Connect Imagine Board to an image source for display.

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_preview_startup.png)
![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_grid_startup.png)
![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_reference_startup.png)

<br/>
<br/>

# Interface

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_menu.png)

* **Panel Display** : Graphical interface
* **Context** : Context options
    * **Preview Context** : Preview context options
        * **Slider** : Cycle through multiple images inside a single file ( Animation, Compressed )
        * **Frame Back** : When paused increment one frame back
        * **Play / Pause** : Toggle Play and Pause when applicable ( Animation )
        * **Frame Forward** : When paused increment one frame forward
        * **Slideshow** : Toggle slideshow of images inside directory
    * **Grid Context** : Grid context options
        * **Bookmark List** : List of Bookmarked directorys
        * **Bookmark Button** : Boomark options
            * **LMB ( Click )** : Go to active bookmark
            * **LMB ( Press )** : Bookmark menu
                * **Bookmark Save** : Save active directory as a bookmark
                * **Bookmark Delete** : Delete active bookmark from the list
    * **Reference Context** : Reference context options
        * **Label Text** : Text shown
        * **Label Font** : Letter font
        * **Label Letter** : Letter size
        * **Label Pen Color** : Letter color
        * **Label Bg Color** : Background color
* **Progress** : Operation progress
* **Slider** : Horizontal slider for index ( Preview, Grid )
* **Mode** : Select mode to display
    * **[Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode_Preview)** : Displays a single image
    * **[Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode_Grid)** : Displays images in a grid fashion
    * **[Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode_Reference)** : Collection of images in a mood board
* **Icons** : Mode specific functions
    * **Folder** : Directory options ( Preview, Grid )
        * **LMB ( Click )** : Opens dialog to select a directory
        * **LMB ( Press)** : Opens menu to move into a nearby directory
    * **Lock** : Locks active board ( Reference )
    * **Color Picker** : Toggle color picker
    * **Context** : Toggle context view
* **Search** : Filter results using keywords, after the word "not" keywords are subtractive to the search. Auto complete uses the keywords on the Keyenter list ( Preview, Grid )
* **Number** : Numerical values for index
* **Settings** : Opens the settings dialog

# Settings Tabs

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_tab_display.png)

* **[Tab Display](https://github.com/EyeOdin/imagine_board/wiki/Tab_Display)** : Display options for each mode
* **[Tab Keyenter](https://github.com/EyeOdin/imagine_board/wiki/Tab_Keyenter)** : Keyenter script
* **[Tab Reorder](https://github.com/EyeOdin/imagine_board/wiki/Tab_Reorder)** : Reorder script
* **[Tab Drive](https://github.com/EyeOdin/imagine_board/wiki/Tab_Drive)** : View and Interact with the Drive
* **[Tab System](https://github.com/EyeOdin/imagine_board/wiki/Tab_System)** : System options
* **[Manual](https://github.com/EyeOdin/imagine_board/wiki)** : Link to the manual
* **[License](https://github.com/EyeOdin/imagine_board/blob/main/LICENSE)** : Link to the license

<br/>
<br/>

# Color Picker

When using the **Color Picker** Imagine Board will send the color directly into [Pigment.O](https://github.com/EyeOdin/Pigment.O) for color managment and will be marked as **Picker [P]**. However if the plugin is not present on the system it sends the color information in SRGB color space into Krita and will be marked as **Picker [SRGB]**. The color picker adds the hex6 code to the clipboard automatically.

<br/>
<br/>

# Supported File Formats

Native
* kra
* krz
* ora
* bundle

Gimp
* xcf

PS
* psd
* psb
* psdt

Static
* bmp
* bw
* cur
* hdr
* icns
* ico
* jpeg
* jpg
* jfif
* pbm
* pcx
* pdd
* pgm
* pic
* png
* ppm
* ras
* rgb
* rgba
* sgi
* tga
* tif
* tiff
* wbmp
* xbm
* xpm

Vector
* svg
* svgz

Animation
* ani
* gif
* webp

Compressed
* zip
* zip2 ( fail safe extension for when Reorder script fails to close the zip )
