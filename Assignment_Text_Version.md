DESIGN AND ANALYSIS OF ALGORITHMS 
SECTION A – Theory Questions (Short Answers)
1.Explain polynomial time reducibility with example.
Ans : In computational complexity theory, the concept of polynomial time reducibility is used to compare the difficulty of decision problems. If a polynomial-time computable function f exists that converts any instance of problem A into an instance of problem B in such a way that: A ≤p B

For the transformed instance, the response to A (Yes/No) is identical to the response to B.

To put it another way, if we can effectively (in polynomial time) transform problem A into problem B, then solving B also provides us with an efficient method to solve A.

Formulation in Mathematics: A ≤p B ⇔ A polynomial-time function f exists such that: x ∈ A ⇔ f(x) ∈ B
For instance:
Think about two issues:

Finding a truth assignment that satisfies a given Boolean formula is known as the Satisfiability Problem, or SAT.

3-SAT: A variant of SAT in which there are precisely three literals in every clause.

The 3-SAT problem (SAT ≤p 3-SAT) is a polynomial reduction of the SAT problem.
This implies that we can create an equivalent 3-SAT formula for any Boolean formula in SAT in polynomial time, such that the original formula is satisfiable if and only if the new one is.
 
2. Define and differentiate:
NP Packet Graph
NP Scheduling Problem
Ans : The NP Packet Graph :
Network flow, routing, and communication issues are commonly modeled using the NP Packet Graph, a graph-based representation of an NP (nondeterministic polynomial-time) problem.
In this illustration:
Packets, routers, or computational tasks are represented by nodes (vertices).
Potential relationships, data transfers, or dependencies are represented by edges.
Finding the best route, lowest cost, or maximum throughput is frequently the aim; this is a computationally challenging and typically NP-complete task.
NP Scheduling Issue

A class of optimization or decision problems known as the NP Scheduling Problem calls for scheduling a group of tasks on scarce resources (such as computers, processors, or time slots) in order to reduce the total completion time or expense.
Because figuring out the best schedule necessitates examining a wide range of potential task arrangements, these problems fall under the NP-complete category.
3.What is a non-deterministic algorithm? Give one example.
Ans : An algorithm that, for a given input, may behave differently on different runs, even though the input stays the same, is said to be non-deterministic.
At specific stages, it is permitted to make "guesses" or decisions; if any of those decisions result in a solution, the algorithm accepts the input.
The Hamiltonian Cycle Problem, for instance, asks whether a cycle exists that visits each vertex exactly once and then returns to the starting point given a graph 𝐺(𝑉,𝐸) G(V,E).

For this problem, a non-deterministic algorithm might:
Guess a vertex sequence.
Check if the sequence creates a Hamiltonian cycle in polynomial time.

The algorithm "accepts" the input if such a sequence is present.
4.What is a state space tree? State two ways to search for an answer node.
Ans : A state space tree is a representation of a problem's potential states or configurations in the search space that is based on a tree.
Every branch in the tree denotes a choice or action that changes one state into another, while each node represents a state (a partial or full solution).

It is frequently used to illustrate the step-by-step exploration of a solution in branch-and-bound algorithms and backtracking.

Two Methods for Finding an Answer Node :

A) DFS, or depth-first search:

1) It follows a branch until it reaches a leaf node (solution or failure), which allows for a thorough exploration of the state space tree.
2) It goes back to investigate other branches if no answer is found.
3) It is utilized in backtracking algorithms such as subset sum, Sudoku, and N-Queens.
4) As an illustration, DFS for N-Queens arranges queens in a rowly fashion until a workable arrangement is discovered.

B )BFS, or breadth-first search:

1) It investigates the tree level by level, looking at every node at one depth before going on to the next.
2) It guarantees that, if all edges have the same cost, the shortest or least expensive solution is found first.
3) It used to solve puzzles and find the shortest path (e.g., 8-puzzle problem).
5.Explain Boolean Satisfiability (SAT) problem with one example.

The Boolean Satisfiability Problem (SAT) is the task of figuring out whether variables in a given Boolean formula have truth values (True/False) assigned to them so that the formula as a whole evaluates to True.

Formally, the SAT problem poses the following question given a Boolean formula F made up of variables, logical AND (∧), OR (∨), and NOT (¬) operations:

"Is there a set of True/False values for the variables that fulfills F?"

The formula is considered satisfiable if such an assignment exists; if not, it is considered unsatisfiable.
      Think about the Boolean formula:

𝐹 = (𝐴∨𝐵) ∧ (¬𝐴∨𝐶)
F=(A∨B)∧(¬A∨C)
We must ascertain whether any combination of A, B, and C renders F = True.
Let's try out one potential task:

A = Untrue
B = Real
C = Real

Now replace:

𝐹 = (𝐹 𝑎 𝑙 𝑠 ∨ 𝑇 𝑟 𝑢 𝑒) ∧ (¬ 𝐹 𝑎 𝑙�𝑒 ∨ 𝑇 𝑟 𝑢 𝑒)
F=(False∨True)∧(¬False∨True)
𝐹 = (𝑇𝑟𝑢𝑒) ∧ (𝑇𝑟𝑢𝑒 ∨ 𝑇𝑟𝑢𝑒)
F=(True)∧(True∨True)
𝐹 = 𝑟 𝑢 𝑒
F = True

6.Define Cook’s Theorem in one line and state one application.

The Boolean Satisfiability Problem (SAT) is NP-Complete, according to Cook's Theorem, which implies that all NP problems can be polynomially reduced to SAT.

Application: By reducing other problems (such as 3-SAT, the Hamiltonian Cycle, or the Traveling Salesman Problem) to SAT, researchers can demonstrate that they are NP-Complete. This is made possible by Cook's Theorem, which serves as the basis for NP-Completeness theory.
7.Differentiate:
•	P, NP, NP-complete, NP-hard
•	Write two examples for each class (short titles only)
Class	Definition	Verification Time	Relation	Examples (2 each)
P (Polynomial Time)	Problems that can be solved and verified in polynomial time by a deterministic algorithm.	Polynomial	Subset of NP	1. Shortest Path Problem 2. Minimum Spanning Tree
NP (Non-deterministic Polynomial Time)	Problems whose solutions can be verified in polynomial time, though finding them may not be polynomial.	Polynomial (verification only)	Contains P	1. Hamiltonian Cycle 2. Subset Sum
NP-Complete	Problems that are both NP and NP-Hard — hardest problems in NP; if one NP-Complete problem is solved in polynomial time, all NP problems can be.	Polynomial (verification)	NP ⊆ NP-Complete ⊆ NP-Hard	1. Boolean SAT (Satisfiability) 2. 3-SAT Problem
NP-Hard	Problems that are at least as hard as NP-Complete problems, but not necessarily in NP (solution may not be verifiable in polynomial time).	May be non-polynomial	Superset of NP-Complete	1. Traveling Salesman (Optimization form) 2. Halting Problem
8.Explain the Hamiltonian Cycle problem in context of NP.

One of the classic NP problems in graph theory is the Hamiltonian Cycle Problem. It asks if there is a cycle in a given graph that goes to every vertex exactly once before returning to the starting vertex.
Formally, the task is to ascertain whether a Hamiltonian cycle that incorporates each vertex v∈V exactly once exists given a graph v = (v,e) G = (V,E).

Regarding NP:
NP is responsible for the Hamiltonian Cycle problem because:
We can check in polynomial time whether a candidate cycle (solution) that has been provided actually visits every vertex exactly once and forms a valid cycle.
But it is known that it is impossible to find such a cycle in polynomial time, so it is NP.
SECTION B – Algorithm Applications & Coding
One-line core logic : By repeatedly choosing the vertex with the smallest tentative distance, Dijkstra's Algorithm determines the shortest path between a single source vertex and every other vertex in a weighted graph with non-negative edge weights.

Algorithm : 

Dijkstra(Graph, source):
1.  Initialize distance[source] = 0
2.  Set distance[v] = ∞ for all other vertices v
3.  Mark all vertices as unvisited
4.  While there are unvisited vertices:
      a. Select vertex u with the smallest distance[u]
      b. Mark u as visited
      c. For each neighbor v of u:
            if distance[u] + weight(u, v) < distance[v]:
                distance[v] = distance[u] + weight(u, v)
5.  Return distance[] array (shortest distances from source)

2.N-Queen Problem
o	Write only the key recursive function.
o	Add minimal comments for clarity.
Ans : def solveNQueens(board, row, N):
    # Base case: All queens are placed
    if row == N:
        print(board)       # or store the valid configuration
        return True
# Try placing a queen in each column of the current row
    for col in range(N):
        if isSafe(board, row, col, N):   # Check if position is safe
            board[row][col] = 1          # Place queen
            solveNQueens(board, row + 1, N)  # Recurse for next row
            board[row][col] = 0          # Backtrack if needed
    return False
3.Dynamic Programming – 0/1 Knapsack Problem
o	Weights: {3, 4, 6, 5}
o	Profits: {2, 3, 1, 4}
o	Capacity: 8
o	Write a DP function/pseudocode and print total profit.

Ans : def knapsack(W, weights, profits, n):
    # Create DP table of size (n+1) x (W+1)
    K = [[0 for x in range(W + 1)] for y in range(n + 1)]
   # Build table K[][] in bottom-up manner
    for i in range(1, n + 1):
        for w in range(1, W + 1):
            if weights[i - 1] <= w:
                K[i][w] = max(profits[i - 1] + K[i - 1][w - weights[i - 1]], K[i - 1][w])
            else:
                K[i][w] = K[i - 1][w]
    return K[n][W]   # Maximum profit
4.Travelling Salesman Problem – Branch & Bound
o	Take nodes A, B, C, D with edge weights (example: AB=10, AC=6, AD=8, BC=5, BD=9, CD=7).
o	State essential pseudocode steps to solve this problem.
Ans : TSP_BranchBound(graph, start):
1.  Initialize best_cost = ∞
2.  Create a priority queue (min-heap) for live nodes
3.  Compute the initial lower bound using reduced cost matrix
4.  Create root node with:
      - Path = [start]
      - Cost = 0
      - Bound = lower_bound
   Push root node into the queue
5.  While queue not empty:
      a. Extract node with minimum bound (least cost estimate)
      b. If node represents a complete tour:
            If cost < best_cost:
                 best_cost = cost
                 best_path = path
      c. Else:
            For each unvisited city:
                - Create a child node by extending path
                - Update cost and recompute bound
                - If bound < best_cost:
                     Push child into the queue
6.  Return best_path and best_cost
5.Floyd-Warshall Algorithm
o	Explain core idea in one short sentence.
o	Write the main function or pseudocode for generating the shortest path matrix.
Ans: Using each vertex as an intermediary node, the Floyd–Warshall Algorithm iteratively improves path estimates to determine the shortest paths between every pair of vertices in a weighted graph.
 Algorithm : def floydWarshall(dist, V):
    # dist is the adjacency matrix of the graph
    for k in range(V):            # Consider each vertex as an intermediate
        for i in range(V):        # Source vertex
            for j in range(V):    # Destination vertex
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    # Print shortest distance matrix
    for i in range(V):
        print(dist[i])
