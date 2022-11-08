### v2.0.0
* Package differences from following version:
  * None

### v2.1.0 
**_Current Master and Development_**
* Required modules:
  * `pandas`
  * `opencv-python`
  * `matplotlib`
  * `configparser`
  * `PySimpleGUI`

* Feature changes:
  * Replaced Absolute, Relative, and Difference threshold methods with a single adaptive threshold method.
    * Adaptive thresholding is far better than previous methods at identifying cells that stand out from the tissue around them.
    * It resolves many of the issues previous methods had with background fluorescence and tissue damage.
  * Thresholds Only replaced with Spreads Only, which reports the difference between background and cell brightness.
  * Minimum and Maximum Area Coefficients replaced with Minimum and Maximum Areas