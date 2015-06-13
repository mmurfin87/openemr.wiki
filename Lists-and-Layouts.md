Lists and Layouts are managed from the interface/super/edit_layout.php and interface/super/edit_list.php. 

This functionality was introduced in commit 3f64172785716a933d50f85d384fc5323347d276 by [[Rod Roark (sunsetsystems)|https://github.com/sunsetsystems]] on Monday, December 10, 2007 and appeared in OpenEMR version 2.9.0 (although there are references to 2.8.4, I can't seem to find if that was actually a release). The tables list_options and layout_options were created in this commit. The commit message noted that it "added customization features for patient demographics". Note the forum posting:
> This is to mention that I checked in some changes to make patient demographics -- and potentially other forms -- more customizable.  This is part of a project for a client.
> 
> There are two new tables, list_options and layout_options.  list_options holds allowed values for short selection lists such as marital status, sex, language, etc.  layout_options controls the selection, positioning and some other attributes of the individual fields within the demographics form, with the possibility to control other forms this way in the future.  You can easily remove selected fields from the form, or add your own.  There are two new sections in the Administration area for maintaining these tables, visible only to users with the admin/super privilege.
> 
> Also I have jazzed up the demographics form with some CSS and JavaScript to organize it into categories, and to make these categories easily visible or hidden.  I didn't use jQuery, but that would probably be a reasonable thing to do.
> 
> Rod
> www.sunsetsystems.com

2007-12-11
[https://sourceforge.net/p/openemr/discussion/202506/thread/ae0ed720/](https://sourceforge.net/p/openemr/discussion/202506/thread/ae0ed720/)

In this commit, the column names of the patient_data table are added manually to the layout_options table as they are to this date, but additional columns were not added to the patient_data table if added to the layout. The functionality was restricted to reordering and modifying input types and lengths (changing to list, setting min/max lengths, setting required/unused/option, etc).

----------
more to come here
----------

Note these comments from users on the forum over the years about the table-altering features

>The layout engine has a counter-intuitive design that the more experienced people are aware of, and that the less experienced users learn the hard way.

>It does not simply control the layout, it controls the database.

>If you add a new field, it not only adds the field to the layout, but it creates a new row in the database. If you delete a field, it deletes the row in the database.

>Because it does this, deleting a field in the layout results in a loss of all of the data that was in that table row. That is why Tony stated to keep the field and just change it to unused.

>Personally, I feel that this design is inappropriate and dangerous. Layout should be separated from database. You should have one area where you modify the database and a separate area where layout is modified.

>David Eschelbacher MD

2013-07-11
https://sourceforge.net/p/openemr/discussion/202506/thread/f28ea946/#6e29