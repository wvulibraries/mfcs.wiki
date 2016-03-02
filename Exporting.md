# Data Cleanup

copy the file *mfcs/public_html/includes/classes/cleanup_mapping_example.php* to *mfcs/public_html/includes/classes/cleanup_mapping.php*

once it is copied it will make the cleanup class available. This file provides an example array that is looped though (in the order in which it is defined) of regular expression patterns to match and their replacements. You can modify this to suite the needs of your data and export requirements. 

some export functions, such as the default Dublin Core export, will test for the existence of this class and use it if it is available.