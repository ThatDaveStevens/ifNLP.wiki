Searches another node based on the value of a property in the first node

~~~~
match (si:Idea)
with si
match (si2:Idea) where si2.description CONTAINS si.name
return si2,si
~~~~

Option to switch between properties