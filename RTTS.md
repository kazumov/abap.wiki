source: [https://wiki.scn.sap.com/wiki/pages/viewpage.action?pageId=42965](https://wiki.scn.sap.com/wiki/pages/viewpage.action?pageId=42965)

## Object Model

```
 CL_ABAP_TYPEDESCR (abstract)
  |
  +‑‑CL_ABAP_DATADESCR (abstract)
  |   |
  |   +‑‑CL_ABAP_ELEMDESCR
  |   |
  |   +‑‑CL_ABAP_REFDESCR
  |   |
  |   +‑‑CL_ABAP_COMPLEXDESCR (abstract)
  |       |
  |       +‑‑CL_ABAP_STRUCTDESCR
  |       |
  |       +‑‑CL_ABAP_TABLEDESCR
  |
  +‑‑CL_ABAP_OBJECTDESCR (abstract)
      |
      +‑‑CL_ABAP_CLASSDESCR
      |
      +‑‑CL_ABAP_INTFDESCR
```

## RTTI
### Methods of [cl_abap_refdescr](https://www.sapdatasheet.org/abap/clas/cl_abap_refdescr.html)
* cl_abap_refdescr->[get_referenced_type( )](#get_referenced_type)
* cl_abap_refdescr->get_ref_to_data( )
* cl_abap_refdescr->get_ref_to_object( )
### Methods of 
* cl_abap_structdescr->get_components( )
### Methods of 
* cl_abap_tabledescr->get_table_line_type( )
### Methods of 
* cl_abap_classdescr->get_super_class_type( )
* cl_abap_classdescr->get_friend_types( ) 
* cl_abap_classdescr->get_class_name( )
* cl_abap_classdescr->is_shared_memory_enabled( )
### Methods of 
* cl_abap_intfdescr->get_interface_type( )
* cl_abap_intfdescr->get_type( )
* cl_abap_intfdescr->get_attribute_type( )
* cl_abap_intfdescr->get_method_parameter_type( )
* cl_abap_intfdescr->get_event_parameter_type( )
## RTTC
### Methods of ...