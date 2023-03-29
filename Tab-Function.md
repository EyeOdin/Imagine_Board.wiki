# Settings
Function>> tab sets a preset operation to be used multiple times and in batch to multiple files while retaining a easy to setup process. It does file management operations to organize image files in order to create better filtering by using a standard naming convention.

![](https://github.com/EyeOdin/imagine_board/blob/main/imagine_board/PREVIEWS/imagine_board_007.png?raw=true)

<br/>

# Naming Convention
`Basename [ key1 key2 ... ].extension`

<br/>

# Source
* **Path** : Set a valid path to a folder or file to be the source image objects for the operation

# Operation
* **Operation** : Input preset operation
* **String** : Input keywords and select the ones for key/rename operations
* **Number** : Input starting number for order operations
* **Destination** : Set a valid path to a folder to receive files for save operations
* **Info** : Display current/last operation results
* **Progress Bar** : Display current operation progress

## Operations
* **>>** : None
* **Key Add** : Add keywords to the filename in brackets
* **Key Replace** : Replace all keywords from the filename in brackets
* **Key Remove** : Remove keywords from the filename in brackets
* **Key Clean** : Clean all keywords from the filename in brackets
* **Key Populate** : Populate string list with keywords from selection
* **Rename Order** : Rename files basename in numerical order
* **Rename Age** : Renames files basename in chronological order
* **Rename Random** : Rename files basename in random order
* **Save Original** : Saves files original basename to the destination
* **Save Order** : Saves files basename in numerical order to the destination
* **Search Null** : Searches Null files that are visually broken and replaces keywords with **NULL**
* **Search Copy** : Searches Copy files that are visually identical and replaces keywords with **COPY**

<br/>

# How to Run a Function>>
Select the settings of the function operation you want to run then do one of the following:
* Context menu of a image and select "Function>>"
* Drag and Drop a set of folders and or Files into the "Preview" or "Grid" panel
* Set a valid path to "Source Path" and press ">>"