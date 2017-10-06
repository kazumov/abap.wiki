# SQL Joins
## Abstract

## Inner Join
````
[--------- set a --------]
              [-------- set b ---------]
              [- result -]
````
````sql
select * from a inner join b on a.key = b.key
````
## Left Join
````
[--------- set a --------]
              [-------- set b ---------]
[-------- result --------]
````

````sql
select * from a left join b on a.key = b.key
````
## Left Join except for intersection with B
````
[--------- set a --------]
              [-------- set b ---------]
[-- result ---]
````
````sql
select * 
````
## Right Join
````
[--------- set a --------]
              [-------- set b ---------]
              [-------- result --------]
````
````sql
select * 
````
## Right Join except for intersection with A
````
[--------- set a --------]
              [-------- set b ---------]
                         [-- result ---]
````
````sql
select * 
````
## Full Join
````
[--------- set a --------]
              [-------- set b ---------]
[--------------- result ---------------]
````
````sql
select * 
````
## Full Join except for intersection
````
[--------- set a --------]
              [-------- set b ---------]
              [- result -]
````
````sql
select * 
````
