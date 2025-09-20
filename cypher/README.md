# Basic Syntax

#### Create nodes and relationships
```cypher
CREATE (adam:User {name: 'Adam'}), (pernilla:User {name: 'Pernilla'}),
(david:User {name: 'David'}),
(adam)-[:FRIEND]->(pernilla), (pernilla)-[:FRIEND]->(david)
```
