# Introduction

Imagine Board displays and organizes images to inspire the imagination.


It has three main modes [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference). It acts as bridge between Krita and the images in the drive.

# Default State

After instalation the docker will present itself empty. Connect to an image source to display.

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_b001.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_b002.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_b003.png)

<br/>

# User Interface

* **Panel** : Display image Panel in various modes
* **Progress** : Operation progress
* **Index Slider** (P/G) : Horizontal slider for index selection
* **Mode** : Select mode to display ( [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference) )
    * **Click** : Open menu to select
    * **Wheel** : Roll to Increment
* **Icons** : Mode specific functions
* **Search** (P/G) : Filter results using positive and negative keywords ( after "not" keywords are negative )
* **Number** : Numerical values
    * **Preview / Grid** : Index and Amount value
    * **Reference** : Zoom and Amount value
* **Settings** : Opens the settings dialog

<br/>

# Settings Tabs

Various options that affect Imagine Board.

* **[Tab Display](https://github.com/EyeOdin/imagine_board/wiki/Tab-Display)** : Display options for each mode
* **[Tab Function](https://github.com/EyeOdin/imagine_board/wiki/Tab-Function)** : Settings for the Function operation script
* **[Tab Python](https://github.com/EyeOdin/imagine_board/wiki/Tab-Python)** : Operation Python text display
* **[Tab System](https://github.com/EyeOdin/imagine_board/wiki/Tab-System)** : System options

<br/>

# Color Picker

When using the **Color Picker** Imagine Board will send the color directly to Pigment.O for color managment. However if the plugin is not present on the system it sends color information in RGB space only and will be marked as **Picker [RGB]**.

<br/>

# Supported File Formats

* kra
* krz
* ora
* bmp
* gif ( preview )
* jpg
* jpeg
* png
* pbm
* pgm
* ppm
* xbm
* xpm
* tiff
* jfif
* psd
* webp ( preview )
* svg
* svgz
* zip ( preview )
