Note on the 'id', 'pid', and 'pubpid' columns in the patient_data table:

>"pid" - The unique identifier of the patient and used in all the tables to identify records that belong to a single unique individual.  This is the unique identifier to use for cross table queries.  Duplicates are not allowed.

>"id" - the unique row identifier in a single table for the MySQL engine to do its job sorting and identifying rows in a specific table.  Generally each each table starts with record "id" = 1 and autoincrements up to the number of rows.  Duplicates are not allowed.

>"pubpid"  -  Used to incorporate historical alpha-numeric chart numbers while converting from paper charts or an older system.  From a developer stand point "pubpid" is not very useful and frequently a pain.  In a new install where there has never been a previous system the "pid" is usually equal to the "pubpid".  So it is hard to see the difference until you do something to cause them to be different.  Duplicates are allowed.

>[....]

>Sam Bowen, MD

2009-03-25
https://sourceforge.net/p/openemr/discussion/202506/thread/801fcd99/

-----

Also note this later unrelated comment by CFAPress:

>To answer your original question, there are three IDs in the patient_data table:

>id - this is unique to the table and used as the primary key
>pid - this is used everywhere in the database and can be considered the real patient ID
>pubpid - this is used lots of places too, just to make life hard  :)

>Jason

2009-08-10
https://sourceforge.net/p/openemr/discussion/202506/thread/a465700f/#97d8/ae43