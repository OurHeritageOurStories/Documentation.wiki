# Hierarchy of data

Archive -> Collection -> Document -> Content

<img src='https://g.gravizo.com/svg?
 digraph G {
   archive [shape=box];
   collection [shape=box];
   document [shape=box];
   content [shape=box];
   archive -> collection;
   collection -> document;
   document -> content;
 }
'/>

# API entities and filter properties

| Entity | Properties|
| ------ | ------ |
| Agent | name |
| Place | name, coordinates |
| Event | name, from date, to date |
| Object | name |

# API entity associations and examples

| . | Agent | Place | Event | Object |
| ------- | ------- | ------- | ------- | ------- |
| Agent | Name | Place of residence| Date of birth | Medal |
| Place | Mayor | Name | Founded | Statue |
| Event | Involved | Happened at | Name | x |
| Object | Belonged to | Made at | Sold | Name |
