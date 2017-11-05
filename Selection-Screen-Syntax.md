* [Selection screens](https://help.sap.com/doc/saphelp_crm700_ehp02/7.0.2.17/en-US/4a/3baed98c412baee10000000a421937/frameset.htm)
* [Selection screen processing](https://help.sap.com/doc/saphelp_crm700_ehp02/7.0.2.17/en-US/4a/43c40d5a503f04e10000000a421937/content.htm)


# Events

````abap
initialization.
* Triggered only once before the screen is presented to a user for the first time
* can be used to initialize selection-screen comments, pushbuttons with values.

at selection-screen.
* Triggered every time a menu option selected, application toolbar pressed, 
* selection-screen pushbutton pressed, <enter> key pressed.

at selection-screen output.
* (1) Triggered after initialization;
* (2) Triggered after at selection-screen event or any of its variant   
*     like at selection-screen on <field> etc. to present refreshed the screen to a user.
*     It can be used to change the properties of selection-screen elements. 

at selection-screen on <field>.
at selection-screen on block <block name>. 
at selection-screen on radiobutton group <radiobutton group name>.
at selection-screen on value-request for <field>. 
at selection-screen on help-request for <field>.
````

# Text label

https://help.sap.com/doc/abapdocu_750_index_htm/7.50/en-US/abapselection-screen_comment.htm

````abap
" position 
selection-screen comment 1(20) lb01 
   for field t01 visible length 21 
   modif id g01 for table node id id1.

" position low/high
selection-screen comment pos_low (20) text-012 
   for field t02 visible length 21 
   modif id g02 for node node id id2.

selection-screen comment pos_high (20) text-013 
   for field t03 visible length 23 
   modif id g01 for node node id id3.
````
# Tab Strip

https://help.sap.com/doc/abapdocu_750_index_htm/7.50/en-US/abapselection-screen_tabbed.htm

# Table

http://zevolving.com/2008/10/display-alv-report-output-in-the-same-selection-screen/

