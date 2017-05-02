# Importing data into MFCS from another system. 

MFCS was designed with easy importing in mind. To import data, you follow the same steps, and use the same methods, as MFCS does internally. 

Importing into MFCS from an external source should be considered destructive. Back up the database before importing. While the importing is happening MFCS should be set to read-only mode. The data should be verified on a development instance of MFCS before running in production. The data should be verified in production before MFCS is returned to a write/normal state. Once MFCS is returned to normal production and data is entered you will be unable to revert to the saved copy of the database and any import errors will need to be corrected on the production database. 

General Steps

1. Create new Object Form in MFCS
2. Create any supporting metadata forms in MFCS, be sure they are properly linked to the Object form. 
1. Back up the MFCS database before beginning
3. Importing scripts should
    * be set to run from the command line only. 
    * be run from inside the MFCS directory
    * Log any errors. 
    * Be run with MFCS in read only mode
    * removed when exporting is finished
1. Import scripts will 
    * read the data from a location
    * create subject headings
    * create objects
    * copy original digital material to the MFCS archival location

**NOTE:** The exact process will vary for each collection that is added to the system. 

## MFCS methods utilized

Remembering that there are 2 types of Objects in MFCS: `Objects` and `Metadata Objects`, and that Metadata Objects are used for subject headings, we add both types of objects using the `objects::add()` method. 

The `objects::add()` method only needs to take two parameters to create an object, the `formId` and the `submissionArray`.

The formID is the MFCS identifier for the form. It appears in the query string when viewing the form.

The submissionArray is an associative array where each key=>value pair is a field in the form. `key` is the **Field Name** on the field, and value is what will be saved for that field in the record. 

Example usage:

```php
$form_id = 1;
$submission_array = array();
$submission_array['title'] = "My Title";
if (objects::add($form_id, $submission_array) === false) {
  // alert/monitoring here
}
```
