# Learnlib in Parallel

## An optimal parallel algorithm for learning DFA

**_by José L. Balcázar, Josep Díaz, Ricard Gavaldà, Osamu Watanabe_**

[`https://dl.acm.org/citation.cfm?id=181110`](https://dl.acm.org/citation.cfm?id=181110)

#### Develop a CRCW PRAM learning algorithm that uses polynomially many processors and exactly learns dfa in time O(n/logn)
* CRCW: concurrent read concurrent write
* PRAM: parallel random access machine
* CRCW PRAM also called **concurrent random-access machine**

## Queries
### Membership Queries
Learnlib's **membership queries** can be grouped into **independent** groups of **dependent** membership queries
* _E.g. Membership queries = ['A', 'B', 'C', 'A.A', 'A.B', 'B.A', 'B.C', 'C.A', 'A.B.B', 'C.A.B']_

Each group of queries can be tested in parallel (on a separate processor)
* _Groups = ['A', 'A.A', 'A.B', 'A.B.B'], ['B', 'B.A', 'B.C'], ['C', 'C.A', 'C.A.B']_

Topologically sort queries within group and test longest query first
* _For group ['C', 'C.A', 'C.A.B'] testing the query 'C.A.B' covers 'C' and 'C.A' as well_

### Equivalence Queries
Create multiple labeled equivalence queries and test them in parallel