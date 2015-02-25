# Experience 1 : Sequential vs parallel factorial (with vs without spawn sub-processes)
## Factorial of 1000000
* Sequential without spawned processes : 8.5 minutes, using on CPU of a quadcore
* Parallel with spawned processed : 3.5 minutes, using all CPU of a quadcore

This is a simple test to prove the usefulness of using parallel processes for computations

_Please note that code was not optimized and a similar experience with Python gave times which took under a minute of computation for the same factorial of a million_.

# Experience 2 : Factorial on multi nodes (computers)
## Factorial of 500000 on three nodes
Factorial was sliced into intervals of 500000/32 then 500000/4 and spawned processes on three nodes, then calculated the result of these slices on a single node (reduce).  
Results of distribution on three nodes did not improve total calculation time compared to the same factorial on one of these nodes which was a quadcore.  
It was noticed that single calculation on each node was fast enough but the reduce step took too long. 
It was concluded that Factorial algorithm is not suitable for map reduce because reduce step did another calculation which was even more complicated then the single calculations (since treating final multiplication of huge numbers)

# Experience 3 : Word counts on multi nodes
## word counts of 200000 lines of a 30MB file on three nodes
Comparaison was done between running the word count algorithm on one node vs three nodes,
the total computation time was similar to max(computation_time_each_node), meaning that distribution did not improve drastically total computation time.  
The slowest computer seemed to spend a lot of time parsing the 30MB file, it is thus assumed that the used algorithm for file reading can be improved in order for each node to handle only a part of the computation and not repeat the ~whole computation.