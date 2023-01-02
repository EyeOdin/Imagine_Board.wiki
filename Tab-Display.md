# Settings
Display tab changes internal settings for it's display and functionality.

 [Preview](https://github.com/EyeOdin/imagine_board/wiki/Mode-Preview), [Grid](https://github.com/EyeOdin/imagine_board/wiki/Mode-Grid) and [Reference](https://github.com/EyeOdin/imagine_board/wiki/Mode-Reference).

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_004.png?raw=true)

<br/>

# Naming Convention
`Basename [ key1 key2 ... ].extension`

<br/>

# UI Elements
* **Filename** : Name of the file
* **Operation** : Input preset operation to run
* **String** : Input keywords on the box and then highlight select the strings to be used on the operation
* **Number** : Input starting counter number to be used on the operation
* **Path** : Set a valid file/folder path to run function
* **Progress Bar** : Function progress bar

## Operations
* **>>** : None
* **Key Add** : Add keywords to the filename in brackets
* **Key Replace** : Replace all keywords from the filename in brackets
* **Key Remove** : Remove keywords from the filename in brackets
* **Key Clean** : Clean all keywords from the filename in brackets
* **Key Populate** : Populate string list with keywords in brackets
* **Rename Order** : Rename files basename in numerical order
* **Rename Age** : Renames files basename in chronological order
* **Rename Random** : Rename files basename in random order
* **Save Original** : Saves files original basename to the panel display directory
* **Save Order** : Saves files basename in numerical order to the panel display directory
* **Search Null** : Searches Null files that are visually broken and **NULL** keyword is set in brackets
* **Search Copy** : Searches Copy files that are visually identical and **COPY** keyword is set in brackets

<br/>

# How to Run a Function>>
Select the settings of the function you want to run (operation, strings and number) then do one of the following
* Context menu of a image and select "Function>>"
* Drag and Drop a set of files/folder into the "Preview" or "Grid" panel.
* Set a valid path to "Path Location" and press "Path Run"