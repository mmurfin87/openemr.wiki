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

# Database Altering Layout Functionality

The patient_data table altering came about because of a thread in the Developers table complaining about the inability of the interface/super/edit_layouts.php UI to move fields from one group to another. https://sourceforge.net/p/openemr/discussion/202506/thread/2cd29333/ .

User CFAPress made the commit 87acc4cbbcc2b4257576b1922fe751b7e847996c on Monday, April 13, 2009 with the commit message noting "bug fix and added logging". This functionality was introduced in the 3.2.0 release. As part of the thread mentioned above, CFAPress commented

>.:| WOW |:.

>Ok, I think there's a monster bug lurking and I was the mad scientist that created it.

>I did not realize that when a field is added/removed from the Demographics layout that the patient_data table has to be altered as well. I believed there was another table that stored the related patient data. (Wouldn't that be nice?!) So, I've got to dig into the code and create the necessary ALTER TABLE commands to fix this bug.

>YIKES!

>Yet again, the deep integration between code and data strikes hard!

>I committed the bug fix to CVS this morning with added logging too.

>I have not figured out the best way to allow a Field to be moved between Groups. There are any number of methods. I'm thinking of a popup menu that allows a Field to be moved or deleted. The button that now only deletes could be turned into a multipurpose one that brings up a popup window to choose: Move or Delete.

>Jason

2009-04-13
https://sourceforge.net/p/openemr/discussion/202506/thread/2cd29333/#b25a/034b

It isn't immediately clear what bug CFAPress was referring to as the one he created prior to this commit (will research this). CFAPress expanded the tables that are affected by adding/removing fields in the Layouts editor in the next commit ae0c6ab80f978b68efd4770a6fafa86355917def on the same day about an hour and a half later. Developer Tony McCormick [expressed concern](https://sourceforge.net/p/openemr/discussion/202506/thread/2cd29333/#b25a/034b/3797) and [so did](https://sourceforge.net/p/openemr/discussion/202506/thread/2cd29333/#b25a/034b/2e34) [[Rod Roark (sunsetsystems)|https://github.com/sunsetsystems]] over modifying the database in this way but it appears that this code made it into the master branch and has been included ever since. CFAPress responded to Tony and Rod's concerns in [this post](https://sourceforge.net/p/openemr/discussion/202506/thread/2cd29333/#b25a/1782) saying it would be easy to rollback the commit - indicating it was already applied - but no further comments were made to the thread and no rollbacks are evident in the commit history as the next commit touching that file occurred by CFAPress again on May 8 (almost a month later) in commit 96c320c202ec7593b8b321c2b790f7ac4c9f33e7 that was unrelated to altering databases.

-----

# Comments on the database-altering functionality of the Layout-Based Fields Engine

Note these comments from users on the forum over the years about the table-altering features:

## User exploring the layouts functionality deleted unspecified fields and was unable to create new patients afterwards

>I have been playing around with demographic layout for quite some time.

>I noticed that whenever I deleted a group/field for that particular layout, I would not be able to create a new patient any more for some reasons. The only way to restore openEMR back is to reinstall it again. Is there a better way to do it?

>The reason why I edited the demographic layout because I only need a couple of information. So, is there a way to do it without messing with the source codes? Or even if need to change the source files, which files need to be edited? From my observation, I noticed that many files would be affected. I might be wrong.

>Please advice.

>Syah

2013-07-11
https://sourceforge.net/p/openemr/discussion/202506/thread/f28ea946/#a898

>Don't delete fields, just make them "unused" and they will disappear off the screen without breaking the database.

>The delete option needs to be removed from that tool.

>--Tony

2013-07-11
https://sourceforge.net/p/openemr/discussion/202506/thread/f28ea946/#36c7

>The layout engine has a counter-intuitive design that the more experienced people are aware of, and that the less experienced users learn the hard way.

>It does not simply control the layout, it controls the database.

>If you add a new field, it not only adds the field to the layout, but it creates a new row in the database. If you delete a field, it deletes the row in the database.

>Because it does this, deleting a field in the layout results in a loss of all of the data that was in that table row. That is why Tony stated to keep the field and just change it to unused.

>Personally, I feel that this design is inappropriate and dangerous. Layout should be separated from database. You should have one area where you modify the database and a separate area where layout is modified.

>David Eschelbacher MD

2013-07-11
https://sourceforge.net/p/openemr/discussion/202506/thread/f28ea946/#6e29

## A different thread:

>Fields not used in Demographics should be changed into unused and DO NOT DELETE these fields! It can have serious problems when deleted.
>You can add as many fields you like.

>Pieter W

2013-11-28
https://sourceforge.net/p/openemr/discussion/202504/thread/73c4419a/#458d

## Someone deleted the social security field by accident: 

>I mistakenly deleted the social security label because I didn't think i would ever need it in Guatemala. Now, the system won't save any of the demographic information and I can't reload the SS # label. Any ideas?
>Thank you!

>Anne Ruch

2014-02-06
https://sourceforge.net/p/openemr/discussion/202504/thread/0f35afe2/#71d9

This was followed up by Kevin Yeh and fsgl discussing how there needed to be warnings on the layout page

>If I had a dollar for every time this issue came up, I might be motivated enough to add stronger warnings in the layout editor.

>Kevin Yeh

2014-02-06 
https://sourceforge.net/p/openemr/discussion/202504/thread/0f35afe2/#2f87

>Since we are not going to get sticky posts anytime soon; sure, go ahead and put a big, fat advisory just below the Demographics Delete button. There is a bold warning for Import Configuration.

>The advisory would be more immediate and potent than a sticky post.

>fsgl

2014-02-06 
https://sourceforge.net/p/openemr/discussion/202504/thread/0f35afe2/#aaed

## User looking for information on how to hide demographics using layout engine

>Can someone tell me how the feature for hiding a field works and will it work for the demographics form. I am trying to keep a field from being displayed when there is information in the SS field.

>Thanks

>Terry

2015-03-07
https://sourceforge.net/p/openemr/discussion/202506/thread/8387cc11/#4784

>Hi Terry,

>Go to Administration/Layouts/Demographics to change field to Unused in the UOR column. This will hide the particular field irrespective of entered data.

>Users in the past have made the mistake of deleting fields in the layout_options table. To their dismay, this maneuver is the quickest way to temporarily toast OpenEMR.

>fsgl

2015-03-07
https://sourceforge.net/p/openemr/discussion/202506/thread/8387cc11/#cf19