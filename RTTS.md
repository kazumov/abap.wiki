# Object Model

```
CL_ABAP_TYPEDESCR
  |
  |‑‑CL_ABAP_DATADESCR
  |   |
  |   |‑‑CL_ABAP_ELEMDESCR
  |   |
  |   |‑‑CL_ABAP_REFDESCR [1](get_referenced_type)
  |   |
  |   |‑‑CL_ABAP_COMPLEXDESCR
  |       |
  |       |‑‑CL_ABAP_STRUCTDESCR
  |       |
  |       |‑‑CL_ABAP_TABLEDESCR
  |
  |‑‑CL_ABAP_OBJECTDESCR
      |
      |‑‑CL_ABAP_CLASSDESCR
      |
      |‑‑CL_ABAP_INTFDESCR
```

# [RTTI](#RTTI)
## Methods
### cl_abap_refdescr->[get_referenced_type](#get_referenced_type)
get_ref_to_data
get_ref_to_object