Welcome to the metamenus wiki!
***



# Class Diagram

![MetaMenusClassDiagram](images/MetaMenusClassDiagram.png)




# Differences from the original

* Updated the readme file and added the .md extension
* The main package fixed minor warnings like
    * Use of semi-colons at end of statements
    * Removed mutlit-statement code lines
    * Bare exception blocks
    * Unsed variables
    * Marked unused MenuID variable name and noted unused method
    * Removed some redundant parentheses in return statements
    * Fixed comparisons to None;  Coded as != None;  should be is not None
    * used import from xx instead of generic import
    * margin width on menu items only works on MSW;  DEFAULT not defined on Mac OS X
    * Question to tacao;  Can we not use _core values;  Seems like a bad practice
    * Changed wx.DEFAULT to wx.core.DEFAULT
    * In class _mmprep __init__ renamed outputfile to output_file in order to be Pythonic
    * Fix ambigious names in demo program
    * Separated out classes into indvidual files
    * Unit tests for new Configuration Singleton

