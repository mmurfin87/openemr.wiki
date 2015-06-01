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

[https://sourceforge.net/p/openemr/discussion/202506/thread/ae0ed720/](https://sourceforge.net/p/openemr/discussion/202506/thread/ae0ed720/)

In this commit, the column names of the patient_data table are added manually to the layout_options table as they are to this date, but additional columns were not added to the patient_data table if added to the layout. The functionality was restricted to reordering and modifying input types and lengths (changing to list, setting min/max lengths, setting required/unused/option, etc).
