Text label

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