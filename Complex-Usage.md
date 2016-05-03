**The contents of this page are not necessary functions of SalesC but may be needed to edit the less accessible aspects of SalesC**

##Change auto-iteration of sale_id
![autoiteratevalue](http://s32.postimg.org/qrsjkkdn9/autoiterate.png)

Changing the value of the constant auto_increment in _mainwindow.c_ will change how products are added to the database. By default (as mentioned in installation) the value of auto_increment is 0 which means that sales require a unique, explicitly set, sale_id. 
If this is changed to 1, new products will automatically be assigned an ID. There are a few complications to this however: 
- This can only be done with the source code variant of SalesC at the moment
- The `make` command must be run afterwards to update the details
- The salesc.db file must be deleted after the change has been made, this will result in a loss of all data relating to SalesC