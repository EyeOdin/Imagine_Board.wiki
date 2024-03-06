# Tab Function>>

Function options.

Function will run an operation to a set of images. Images can come from various Sources and be placed onto a Destination after the operation is completed. The operation will cycle over every image file in a array fashion.

The main goal of Function is to help cataloging images

![Picture](https://raw.githubusercontent.com/EyeOdin/imagine_board/master/imagine_board/PREVIEWS/ib_m002.png)

# Path

* **Source** : Valid folder / file path as Source
* **Destination** : Valid folder path as Destination
* **Run** : Run Function ( uses Source and Destination )

# Options

* **Panel** : Toggle Drag&Drop behaviour on panels
    * **Preview** : Preview panel behaviour ( Open image on folder and Run Function )
    * **Grid** : Grid panel behaviour ( Open image on folder and Run Function )
    * **Reference** : Reference panel behaviour ( Insert image pin and Run Function )
* **Operation** : Select active operation
    * **NONE** : None
    * **KEY_ADD** (S) : Rename an add a key word
    * **KEY_REPLACE** (S) : Rename by replacing the key words
    * **KEY_REMOVE** (S) : Rename by removing the given keywords
    * **KEY_CLEAN** : Rename by removing all keywords
    * **RENAME_ORDER** (SN) : Rename filename with a numerical sequence
    * **SAVE_ORDER** (SN) : Save file to destination path with filename and numerical sequence
    * **SAVE_ORIGINAL** : Save file with the original filename
    * **SEARCH_KEY** : Search keywords from a folder / file
    * **SEARCH_NULL** : Search for broken image files
    * **SEARCH_COPY** : Search for repeated images
    * **PYTHON_SCRIPT** (PY) : Run python script on a image file ( check [Tab Python](https://github.com/EyeOdin/imagine_board/wiki/Tab-Python) for info )
* **Number** : Number value used for an operation
* **String** : Selected strings from the list are used for operation
* **Progress** : Display of the operation progress

# How to Use Function>>

Select the settings for the function operation and then do one of the following:

* Set a valid path to Source or Destination and press ">"
* Context menu of an image and select "Function>>" with the given operation
* Drag&Drop a set of Folders and or Files into the panels with "Drop Runs Operation" active

# Naming Convention

`Basename [ key1 key2 ... ].extension`

