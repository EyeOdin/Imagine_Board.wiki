# Introduction

Imagine Board displays and organizes images to inspire the imagination.

<br/>

# Interface Installed

After instalation the docker will present itself empty. Connect to image sources to display.

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_preview_a.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_grid_a.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_reference_a.png)

# Interface

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_interface.png)

* **Panel** : Graphical interface and Display
* **Context** : Display context options
* **Progress** : Operation progress
* **Slider** : Horizontal slider for index selection
* **Mode** : Select mode to display ( Click, Wheel )
    * **[Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode_Preview)** : Displays an image with the best resolution possible
    * **[Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode_Grid)** : Arrages images in a folder on a grid fashion
    * **[Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode_Reference)** : Collection of images in a mood board from various sources
* **Icons** : Mode specific functions
* **Search** : Filter results using keywords ( after the word "not" keywords are negative for the search )
* **Number** : Numerical values
    * **Preview / Grid** : Index and Amount
    * **Reference** : Selected and Amount
* **Settings** : Opens the settings dialog

<br/>

# Settings Tabs

Various options that affect Imagine Board and others.

* **[Tab Display](https://github.com/EyeOdin/imagine_board/wiki/Tab_Display)** : Display options for each mode
* **[Tab Keyenter](https://github.com/EyeOdin/imagine_board/wiki/Tab_Keyenter)** : Keyenter script
* **[Tab Reorder](https://github.com/EyeOdin/imagine_board/wiki/Tab_Reorder)** : Reorder script
* **[Tab Drive](https://github.com/EyeOdin/imagine_board/wiki/Tab_Drive)** : View and Interact with the Drive
* **[Tab System](https://github.com/EyeOdin/imagine_board/wiki/Tab_System)** : System options
* **[Manual](https://github.com/EyeOdin/imagine_board/wiki)** : Link to the manual
* **[License](https://github.com/EyeOdin/imagine_board/blob/main/LICENSE)** : Link to the license

<br/>

# Color Picker

When using the **Color Picker** Imagine Board will send the color directly into [Pigment.O](https://github.com/EyeOdin/Pigment.O) for color managment and will be marked as **Picker [P]**.
However if the plugin is not present on the system it sends the color information in RGB color space only into Krita and will be marked as **Picker [RGB]**.
The color picker adds the hex6 code to the clipboard automatically.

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
* zip2 ( fail safe )
