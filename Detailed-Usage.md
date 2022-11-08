**Page Contents**
* [Starting SCC](#starting-scc)
* [Batch Mode and Preview Mode Parameters](#batch-mode-and-preview-mode-parameters)
  * [Spreads Only](#spreads-only)
  * [Make Output Images](#make-output-images)
  * [Selection Strength](#selection-strength)
  * [Fluorescent](#fluorescent)
  * [Size](#size)
  * [Minimum and Maximum Area](#minimum-and-maximum-area)
  * [Circularity Threshold](#circularity-threshold)
  * [Channel Identifier](#channel-identifier)
* [Co-expression Parameters](#co-expression-parameters)
  * [Select Contour Files](#select-contour-files)
  * [Add Contours to Output Images](#add-contours-to-output-images)

---
## Starting SCC

* Run Anaconda Prompt

* Run `conda activate <environment name>`

* Navigate to the location of scc.py, in the SimpylCellCounter directory
  * Use the `cd` (change directory) command
    * The format is `cd <path to directory>`
    * Absolute paths (e.g., `cd C:\Users\ReevesC\Documents\ArguelloLab\SimpylCellCounter`) and relative paths (e.g., if I were in the "Documents" directory, `cd ArguelloLab\SimpylCellCounter`) are both valid
    * Use `cd ~` to navigate to your home directory (i.e., "C:\Users\ReevesC" for me)
    * Use `cd ..` to navigate up one directory if need be
    * Pressing Tab will autocomplete entries
    * The `ls` command will display a list of directories and files in the current directory
  * **Tip:** You can copy the address of scc.py in File Explorer or Finder and paste it into the "cd" command to avoid typing

* Run `python scc.py`
  * After a few seconds, SCC's GUI should pop up

---
## Editing and Saving Parameters
Parameters can all be adjusted in the current instance of SCC, but their states will not be saved across instances. However, parameters can be exported and stored in a .ini config file which can then be imported into another instance.

To export the current parameters, select the Config dropdown at the top left of the GUI. Then select Export and choose a file name and location.

To import a past set of parameters, select Import in the Config dropdown and navigate to the desired file.
* **Note:** Old config files may not work after you update SCC. However, parameters can still be manually retrieved from config files by opening them in a text editor such as NotePad or TextEdit.

---
## Batch Mode and Preview Mode Parameters
![image](https://user-images.githubusercontent.com/38331558/200382658-98793700-654e-4b65-9905-828bd68d7b7d.png)<BR>
_Preview Mode allows the user to select a single image which SCC will quickly analyze and give a detailed visual output. Use to determine whether your parameters are well tuned to your data set._

_Batch Mode allows the user to select a folder within which SCC will analyze all images and output cell counts and summary data for each._


### Spreads Only
* Checkbox
* Batch mode will not count cells and will only report the background brightness of each image and the difference in brightness between the background and cells in the image. Use to quickly get an overview of the data set and an idea of how strong selection strength should be.

### Make Output Images
* Checkbox
* Batch mode will output copies of each image it analyzes with cells and filtered contours outlined. A legend with counts is displayed at the top left of each image.

### Selection Strength
* Float [0.0, 50.0]
* How strongly tissue must contrast the tissue around it to become a contour. Higher values will restrict counts to more contrasting cells.

### Fluorescent
* Checkbox
* Whether the images being analyzed are fluorescent. **Note:** SCC will not work on bright-field and fluorescent images simultaneously.

### Size
* Integer [1, 100]
* The minimum radius, in pixels regions of contrasting tissue must be to become a contour. This will approximately be the pixel radius of the smallest cells counted.

### Minimum and Maximum Area
* Integer [0, 4,000], Integer [0, 10,000]
* The range of areas contained within contours which will pass the area filter. Non-Spreads-Only Batch Mode outputs the average area of counted cells, which can help in tuning this parameter.

### Circularity Threshold
* Float [0.00, 1.00]
* The minimum degree of circularity a contour must have to pass the circularity filter. Higher values will restrict counts to more circular cells.

### Channel Identifier
* String
* The string that is part of the name of each image in the channel currently being analyzed. Only fill in if analyzing a channel for future coexpression analysis. Leaving blank will cause SCC to not store the location of each counted cell.
* E.g., if images of the same tissue on different channels were named `subj45_vHPP_4_L_cFOS.png` and `subj45_vHPP_4_L_CTB.png`, their channel identifiers would be `cFOS` and `CTB`, respectively

---
## Co-expression Parameters
![image_2022-11-07_135615511](https://user-images.githubusercontent.com/38331558/200391897-ce41b297-868a-4044-abd5-578ba6381a2f.png)<BR>
_The Co-expression tab serves to identify cells that appear in the same locations on previously analyzed datasets run with the Channel Identifier parameter filled in._

**IMPORTANT:** When analyzing tissue for co-expression, images of the same tissue _must_ have the _exact same_ name, other than the Channel Identifier for each.
* E.g., if analyzing a dataset of cFos and CTB images, file names could look like `subj45_vHPP_4_L_cFOS.png` and `subj45_vHPP_4_L_CTB.png`.

### Select Contour Files
* .npz files are the contour files saved from previous Batch Mode instances, and are saved under the same name as the .csv output file for each such instance.
* SCC will look for cells expressed on _all_ channels in files; i.e., if three files are selected, SCC will only count cells appearing on all three channels.

### Add Contours to Output Images
* Checkbox
* Co-expression Analysis will create new output images with co-expressing cells outlined. If output images already exist from Batch Mode runs, co-expression will add on to them; otherwise, the new output images will have only co-expressing cells outlined.

---
For help interpreting SCC's outputs, check out [SCC Outputs](SCC-Outputs)