iPhone Messages Database Schema
===============================

(Copied from README.)

`message` table
---------------
    CREATE TABLE message 
        (ROWID INTEGER PRIMARY KEY AUTOINCREMENT, 
         address TEXT, 
         date INTEGER, 
         text TEXT, 
         flags INTEGER, 
         replace INTEGER, 
         svc_center TEXT, 
         group_id INTEGER, 
         association_id INTEGER, 
         height INTEGER, 
         UIFlags INTEGER, 
         version INTEGER, 
         subject TEXT, 
         country TEXT, 
         headers BLOB, 
         recipients BLOB, 
         read INTEGER,
         madrid_attributedBody BLOB, 
         madrid_handle TEXT, 
         madrid_version INTEGER, 
         madrid_guid TEXT, 
         madrid_type INTEGER, 
         madrid_roomname TEXT, 
         madrid_service TEXT, 
         madrid_account TEXT, 
         madrid_flags INTEGER, 
         madrid_attachmentInfo BLOB, 
         madrid_url TEXT, 
         madrid_error INTEGER, 
         is_madrid INTEGER, 
         madrid_date_read INTEGER, 
         madrid_date_delivered INTEGER, 
         madrid_account_guid TEXT);

Helpful Links
-------------
  * http://www.slideshare.net/hrgeeks/iphone-forensics-without-the-iphone
  * http://damon.durandfamily.org/archives/000487.html
  * http://linuxsleuthing.blogspot.com/2011/02/parsing-iphone-sms-database.html
  * http://www.scip.ch/?labs.20111103
  * http://d.hatena.ne.jp/sak_65536/20111017/1318829688
  
(The last two links are good for iOS5 schema discussions.  Google Translate
was a big help here!)
