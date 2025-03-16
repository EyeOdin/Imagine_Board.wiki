# Tab Function>>

Function is a image batch processor with the goal of sorting images by using a standard naming convention. Images can come from a "Source" and be placed onto a "Destination". Function will cycle over every image file presented and apply the active operation or script.

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_m002.png)

# Path

* **Source** : Valid folder / file path as Source
* **Destination** : Valid folder path as Destination
* **Run** : Run Function ( uses Source and Destination )

# Options

* **Operation** : Active operation
    * **NONE** : None
    * **KEY_ADD** (S) : Rename an add a key word
    * **KEY_REPLACE** (S) : Rename by replacing the key words
    * **KEY_REMOVE** (S) : Rename by removing the given keywords
    * **KEY_CLEAN** : Rename by removing all keywords
    * **RENAME_ORDER** (SN) : Rename filename with a numerical sequence
    * **RENAME EXTENSION** (S) : Rename filename extension ( is not format conversion )
    * **SAVE_ORDER** (SN) : Save file to destination path with filename and numerical sequence
    * **SAVE_ORIGINAL** : Save file with the original filename
    * **SEARCH_KEY** : Search keywords from a folder / file
    * **SEARCH_NULL** : Search for broken image files
    * **SEARCH_COPY** : Search for repeated images
    * **PYTHON_SCRIPT** (PY) : Run python script on a image file ( check [Tab Python](https://github.com/EyeOdin/imagine_board/wiki/Tab-Python) for info )
* **Reset Operation** : Reset the operation to None
* **Number** : Number value used for an operation
* **Reset Number** : Reset the number to one
* **String** : Selected strings from the list are used for operation
* **Reset String** : Reset the string list to none
* **Drop Area** : Drop a collection of images to apply the operation
* **Progress** : Display of the operation progress

# How to Use Function>>

Select the settings for the function operation and then do one of the following:

* Set a valid path to Source or Destination and press Run ( ">" )
* Context menu of an image and select "Function>>" with the given active operation
* Drag&Drop a set of Folders and or Files into the Drop Area to run the given operation

# Naming Convention

`Basename [ key1 key2 ... ].extension`
