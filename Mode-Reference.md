# Mode Reference

Reference creates boards from various sources. An independant mode that can act as a favorites list from the computer or the internet. 

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_d003.png)

# Interaction

* **LMB** : Active Pin select
    * **PIN + LMB + Drag** : Pin Move ( snaps with CTRL / SHIFT / ALT )
    * **NONE + LMB + Drag** : Box Select
* **MMB** : Active Pin select
    * **MMB + Drag** : Camera Pan
    * **MMB + Wheel** : Camera Zoom
* **RMB** : Context Menu
* **SHIFT** : Camera options
    * **SHIFT + LMB + Drag** : Camera Pan
    * **SHIFT + RMB + Drag** : Camera Zoom
* **CTRL** : Selection options
    * **PIN + CTRL + Click** : Pin Select Toggle
    * **CTRL + LMB + Drag** : Box Select
    * **CTRL + RMB + Drag** : Box Deselect
    * **CTRL + LMB x2** : Select all
    * **CTRL + RMB x2** : Deselect all
* **ALT** : Drag and Drop options
    * **PIN + ALT + Click + Drag** : Pin image Drag and Drop
* **CTRL + SHIFT** : Pin Transform ( Pins with image and text behave different )
    * **CTRL + SHIFT + LMB + Drag + NODE_OUTSIDE** : Pin Scale ( snaps with cursor over node )
    * **CTRL + SHIFT + LMB + Drag + NODE_CENTER** : Pin Rotate ( snaps always )
* **CTRL + SHIFT + ALT + LMB** : Pin Preview
* **Browse Minus / Plus** : None
* **Drop Image In** : Defaults to insert Pin image

<br/>

# Context Menu

* **Board Fit** : Fits all Pins to the available space
* **Insert Pin** : Input image URL to insert Pin
* **Full Screen** : Maximizes Imagine Board
* **Label** : Label options
    * **Create** : Create a Text Pin
    * **Edit** : Open the Text Pin Interface
* **Pin** : Pin options
    * **File Location** : Highlight file location in the operating system
    * **Copy Path** : Copy to the Clipboard the file location
    * **Save To** : Save Pin image to location
* **Pack** : Pack selected pins to a given algorithm
    * **Linear Grid** : Simple grid ( recommended )
    * **Linear Row** : Single Row
    * **Linear Column** : Single Column
    * **Linear Pile** : One Pile
    * **Optimal Area** : Sort by Area
    * **Optimal Perimeter** : Sort by Perimeter
    * **Optimal Ratio** : Sort by Ratio
    * **Optimal Class** : Sort by Class
* **Reset** : Reset transformation options
    * **Rotation** : Reset Rotations of selected pins
    * **Scale** : Reset Scale of selected pins
* **Edit** : Edit options
    * **View Grayscale** : Toggle image display in Grayscale
    * **Flip Horizontal** : Toggle image display fliped horizontally
    * **Flip Vertical** : Toggle image display fliped vertically
    * **Reset** : Reset all edit options
* **Color** : Color options
    * **Picker** : Toggle color picker state ( LMB to pick color )
    * **Analyze** : Send image into [Pigment.O](https://github.com/EyeOdin/Pigment.O) to be analyzed
* **Insert** : Insert Options
    * **Document** : Image as a new document
    * **Layer** : Image as a new layer
    * **Reference** : Image as a new reference
* **Rebase** : Search selected pins in another location
* **Delete** : Delete selected pins

<br/>

# Mode Icons

Reference mode options

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_i003.png)

* **Stop** : Stop packing process while organizing
* **Link** : Link board options and toggle state
    * **Toggle True** : Auto-Load KRA boards into EO file
    * **Toggle False** : None
    * **File** : EO board file options ( minimum one file is recomended )
        * **New** : Create a new EO board file
        * **Open** : Open a EO board file
        * **Save As** : Save EO board as 
        * **Export** : Export board into a single EO file without dependencys
        * **Download** : Export all pin images to a location
    * **Link** : KRA board file options
        * **Load** : Load KRA board into EO file
        * **Save** : Save EO board into KRA file

<br/>
