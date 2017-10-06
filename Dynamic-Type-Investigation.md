Source: https://github.com/kazumov/abap/blob/master/examples/dynamic-table-type.abap

## Abstract

The internal table moves through methods of classes without reference to its data type.
After the passing into the class method, we should perform some additional actions to define the data type of the internal table, retrieved as a method argument.

## Data flow
````
stage:         main           --->  class processor   --->      class worker
data:  itab type table of rep ---> <t> type any table ---> some_tab type index table
````
## The solution

````abap
". . .
data: r_des type ref to cl_abap_structdescr,
      r_some_tab type ref to data.
field-symbols: <f_some_tab> type any.
". . .
create data r_some_tab like line of some_tab. " SOME_TAB is an importing field
assign r_some_tab->* to <f_some_tab>.
        
r_des ?= cl_abap_typedescr=>describe_by_data( <f_some_tab> ).
". . .
````