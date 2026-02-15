Here’s a **structured, detailed course outline for mastering Graphs in DSA using C++**, tailored for a step-by-step learning journey. This roadmap blends theory, coding practice, and problem-solving strategies.

---

## 📘 Course Outline: Graphs in DSA (C++)

### **1. Foundations**
- **Introduction to Graphs**
  - Definition, types (directed/undirected, weighted/unweighted)
  - Real-world applications (networks, maps, social graphs)
- **Graph Representations**
  - Adjacency Matrix (pros/cons)
  - Adjacency List (using vectors, lists, maps in C++)
  - Edge List

---

### **2. Traversal Techniques**
- **Breadth-First Search (BFS)**
  - Queue-based implementation
  - Applications: shortest path in unweighted graphs
- **Depth-First Search (DFS)**
  - Recursive & iterative (stack-based) approaches
  - Applications: cycle detection, connectivity

---

### **3. Core Graph Problems**
- **Connected Components**
  - BFS/DFS-based solutions
- **Cycle Detection**
  - Directed vs. undirected graphs
  - Using DFS and Union-Find
- **Topological Sorting**
  - Kahn’s Algorithm (BFS)
  - DFS-based approach

---

### **4. Shortest Path Algorithms**
- **Dijkstra’s Algorithm**
  - Priority queue (min-heap) implementation
- **Bellman-Ford Algorithm**
  - Handling negative weights
- **Floyd-Warshall Algorithm**
  - All-pairs shortest path
- **BFS for Unweighted Graphs**

---

### **5. Minimum Spanning Tree (MST)**
- **Prim’s Algorithm**
  - Using priority queue
- **Kruskal’s Algorithm**
  - Union-Find (Disjoint Set Union)

---

### **6. Advanced Topics**
- **Graph Coloring**
  - Bipartite check
  - Chromatic number basics
- **Strongly Connected Components (SCC)**
  - Kosaraju’s Algorithm
  - Tarjan’s Algorithm
- **Bridges and Articulation Points**
  - DFS low-link values
- **Network Flow**
  - Ford-Fulkerson
  - Edmonds-Karp

---

### **7. Practice & Applications**
- **LeetCode / Codeforces Problems**
  - Shortest path, cycle detection, bipartite graphs
- **Real-world Projects**
  - Social network analysis
  - Routing systems
  - Dependency resolution

---

## 🛠️ Implementation Notes (C++)
- Use **STL containers**: `vector`, `list`, `queue`, `priority_queue`, `unordered_map`.
- For Union-Find: implement path compression + union by rank.
- For performance: prefer adjacency lists over matrices for sparse graphs.

---

## 📚 Suggested Learning Flow
1. Start with **representation + BFS/DFS**.
2. Move to **shortest paths (Dijkstra, Bellman-Ford)**.
3. Learn **MST algorithms (Prim, Kruskal)**.
4. Explore **advanced algorithms (SCC, flows)**.
5. Practice extensively on **competitive programming platforms**.

---

👉 To make this interactive, I can generate **flashcards** for quick revision (e.g., BFS steps, Dijkstra’s complexity) and **quizzes** to test your understanding after each module. Would you like me to prepare those alongside this course so you can study in a structured way?
# Module 1: Introduction to Graphs

## What is a Graph?

A graph is a non-linear data structure consisting of vertices (also called nodes) and edges that connect these vertices. Graphs are used to represent relationships between different objects.

### Formal Definition
A graph G = (V, E) consists of:
- V: A set of vertices (nodes)
- E: A set of edges connecting pairs of vertices

## Basic Graph Terminology

### Vertex (Node)
- A fundamental unit of a graph
- Can represent any entity: person, city, computer, etc.

### Edge
- Connects two vertices
- Can be directed or undirected
- Can have weight (cost) associated with it

### Types of Graphs

#### 1. Directed Graph (Digraph)
- Edges have direction
- Edge (u, v) is different from (v, u)
- Example: Twitter follow relationships

#### 2. Undirected Graph
- Edges have no direction
- Edge (u, v) is the same as (v, u)
- Example: Facebook friendships

#### 3. Weighted Graph
- Edges have associated weights/costs
- Example: Road networks with distances

#### 4. Unweighted Graph
- All edges have equal weight (typically 1)

### Important Terms

- **Degree**: Number of edges connected to a vertex
  - In-degree: Number of incoming edges (directed graphs)
  - Out-degree: Number of outgoing edges (directed graphs)

- **Path**: Sequence of vertices connected by edges
- **Cycle**: Path that starts and ends at the same vertex
- **Connected Graph**: Every vertex is reachable from every other vertex
- **Complete Graph**: Every pair of vertices is connected by an edge

## Real-World Applications

### 1. Social Networks
- Vertices: Users
- Edges: Friendships/follows
- Applications: Friend recommendations, community detection

### 2. Transportation Networks
- Vertices: Cities/Stations
- Edges: Roads/Routes
- Applications: GPS navigation, route optimization

### 3. Computer Networks
- Vertices: Computers/Routers
- Edges: Network connections
- Applications: Routing protocols, network analysis

### 4. Web Graph
- Vertices: Web pages
- Edges: Hyperlinks
- Applications: Page ranking, web crawling

### 5. Dependency Graphs
- Vertices: Tasks/Modules
- Edges: Dependencies
- Applications: Task scheduling, build systems

## Graph Properties

### 1. Connectivity
- Connected vs Disconnected graphs
- Strongly connected (directed graphs)

### 2. Density
- Sparse graphs: Few edges relative to vertices
- Dense graphs: Many edges relative to vertices

### 3. Acyclicity
- Acyclic graphs: No cycles
- Trees: Connected acyclic graphs
- DAGs: Directed acyclic graphs

## Mathematical Properties

For a graph with V vertices:
- Maximum edges in undirected graph: V(V-1)/2
- Maximum edges in directed graph: V(V-1)
- Complete graph: Has maximum possible edges

## Example: Simple Graph

Consider a simple social network:
- Vertices: {Alice, Bob, Charlie, Diana}
- Edges: {(Alice,Bob), (Bob,Charlie), (Charlie,Diana), (Diana,Alice)}

This represents a cycle of 4 people where each person is friends with exactly 2 others.

## Next Steps

In the next module, we'll learn how to represent graphs in code using different data structures, and implement our first graph class in C++.
# Graph Types and Classifications

## Classification by Direction

### 1. Directed Graphs (Digraphs)
```
A → B → C
↓         ↓
D ← E ← F
```

**Characteristics:**
- Edges have specific direction
- (u, v) ≠ (v, u)
- Used for one-way relationships

**Examples:**
- Twitter follows
- Web page links
- Dependency relationships

### 2. Undirected Graphs
```
A — B — C
|   |   |
D — E — F
```

**Characteristics:**
- Edges are bidirectional
- (u, v) = (v, u)
- Used for mutual relationships

**Examples:**
- Facebook friendships
- Road networks (two-way streets)
- Chemical bonds

## Classification by Weight

### 1. Weighted Graphs
```
A --5-- B --3-- C
 \      / \      /
  2    4   1    6
   \  /     \  /
    D --7-- E
```

**Characteristics:**
- Each edge has an associated weight/cost
- Weights can represent distance, time, cost, etc.

**Applications:**
- GPS navigation (distances)
- Network routing (bandwidth)
- Financial networks (transaction costs)

### 2. Unweighted Graphs
```
A — B — C
|   |   |
D — E — F
```

**Characteristics:**
- All edges have equal weight (typically 1)
- Simpler to implement and analyze

**Applications:**
- Social connections
- Game maps (unit movement cost)
- Logical relationships

## Classification by Structure

### 1. Simple Graphs
- No self-loops (edges from vertex to itself)
- No multiple edges between same vertices
- Most common type in algorithms

### 2. Multigraphs
- Can have multiple edges between vertices
- Can have self-loops
- Used in specialized applications

### 3. Complete Graphs
```
    A
   /|\
  / | \
 B—C—D
  \ | /
   \|/
    E
```

**Characteristics:**
- Every vertex connected to every other vertex
- Notation: Kₙ (complete graph with n vertices)
- Maximum number of edges

**Properties:**
- Undirected: n(n-1)/2 edges
- Directed: n(n-1) edges

### 4. Bipartite Graphs
```
X₁ — Y₁    X₃ — Y₂
|    |      |
X₂ — Y₃    X₄ — Y₁
```

**Characteristics:**
- Vertices can be divided into two disjoint sets
- No edges within the same set
- All edges go between sets

**Applications:**
- Matching problems
- Job assignments
- Resource allocation

## Special Graph Types

### 1. Trees
```
      A
     / \
    B   C
   / \   \
  D   E   F
```

**Characteristics:**
- Connected acyclic graph
- Exactly n-1 edges for n vertices
- Unique path between any two vertices

**Types:**
- Binary trees
- Rooted trees
- Spanning trees

### 2. Directed Acyclic Graphs (DAGs)
```
A → B → C → D
↓   ↓   ↓
E → F → G
```

**Characteristics:**
- Directed graph with no cycles
- Topological ordering exists
- Used for dependencies and scheduling

**Applications:**
- Task scheduling
- Build systems
- Version control (Git)

### 3. Regular Graphs
- All vertices have the same degree
- k-regular: every vertex has degree k
- Examples: cycles, complete graphs

### 4. Planar Graphs
- Can be drawn on a plane without edge crossings
- Important in circuit design and geography
- Euler's formula: V - E + F = 2

## Graph Properties Summary

| Property | Description | Example |
|----------|-------------|---------|
| Connected | Every vertex reachable from every other | Road network |
| Complete | Every pair of vertices connected | Small team |
| Sparse | Few edges (E ≈ V) | Social network |
| Dense | Many edges (E ≈ V²) | Neural network |
| Acyclic | No cycles | Family tree |
| Bipartite | Two-colorable | Job assignments |

## Choosing the Right Graph Type

### For Social Networks:
- Use: Undirected, unweighted graph
- Reason: Mutual relationships, equal importance

### For Navigation:
- Use: Directed, weighted graph
- Reason: One-way streets, varying distances

### For Dependencies:
- Use: DAG, unweighted
- Reason: No circular dependencies, logical ordering

### For Transportation:
- Use: Undirected, weighted
- Reason: Two-way travel, distance costs

## Practice Problems

1. Identify the graph type for:
   - Instagram follows
   - Road map with one-way streets
   - Family tree
   - Airport connections with flight times

2. Draw examples of:
   - A complete graph with 4 vertices
   - A bipartite graph with 6 vertices
   - A DAG with 5 vertices
   - A tree with 7 vertices

3. Determine if these graphs are possible:
   - A disconnected complete graph
   - A cyclic tree
   - A bipartite complete graph
   - A DAG with a cycle

## Next Steps

Now that you understand different graph types, let's move to Module 2 where we'll learn how to represent these graphs in C++ code using various data structures.
# Graph Representation Comparison

## Overview

Different graph representations have different trade-offs in terms of space complexity, time complexity for operations, and ease of implementation. This guide helps you choose the right representation for your specific needs.

## 1. Adjacency Matrix

### Structure
```
   0 1 2 3 4
0 [0 1 0 1 0]
1 [1 0 1 0 1]
2 [0 1 0 1 1]
3 [1 0 1 0 0]
4 [0 1 1 0 0]
```

### Space Complexity
- **Space**: O(V²) where V is number of vertices
- Always uses V² space regardless of number of edges
- Good for dense graphs where E ≈ V²

### Time Complexity
| Operation | Complexity | Description |
|-----------|------------|-------------|
| Add Edge | O(1) | Direct access to matrix cell |
| Remove Edge | O(1) | Direct access to matrix cell |
| Check Edge | O(1) | Direct access to matrix cell |
| Get Neighbors | O(V) | Must scan entire row |
| Get Degree | O(V) | Must scan entire row |

### Advantages
✅ **Fast edge operations** - O(1) for add, remove, check
✅ **Simple implementation** - Easy to understand and code
✅ **Good for dense graphs** - Efficient when many edges exist
✅ **Constant time edge queries** - Perfect for algorithms that frequently check edges

### Disadvantages
❌ **High memory usage** - O(V²) even for sparse graphs
❌ **Slow neighbor iteration** - O(V) to find all neighbors
❌ **Inefficient for large graphs** - Memory becomes limiting factor
❌ **Wasted space** - Most entries are 0 in sparse graphs

### Best Use Cases
- **Dense graphs** (E > V²/4)
- **Algorithms with many edge queries** (like Floyd-Warshall)
- **Small graphs** where memory isn't a concern
- **Graphs with frequent edge weight updates**

## 2. Adjacency List

### Structure
```
0: [1, 3]
1: [0, 2, 4]
2: [1, 3, 4]
3: [0, 2]
4: [1, 2]
```

### Space Complexity
- **Space**: O(V + E) where V is vertices, E is edges
- Scales with actual number of edges
- Efficient for sparse graphs

### Time Complexity
| Operation | Complexity | Description |
|-----------|------------|-------------|
| Add Edge | O(1) | Add to end of list |
| Remove Edge | O(E) | Must search in adjacency list |
| Check Edge | O(degree) | Search in adjacency list |
| Get Neighbors | O(degree) | Direct access to list |
| Get Degree | O(1) | List size |

### Advantages
✅ **Memory efficient** - O(V + E) space
✅ **Fast neighbor iteration** - O(degree) for neighbors
✅ **Good for sparse graphs** - Most real-world graphs
✅ **Scalable** - Handles large graphs well

### Disadvantages
❌ **Slower edge queries** - O(degree) to check edge existence
❌ **Edge removal is expensive** - O(degree) to find and remove
❌ **More complex implementation** - Need to manage lists
❌ **No constant time edge access** - Must search lists

### Best Use Cases
- **Sparse graphs** (E << V²)
- **Algorithms with neighbor traversal** (BFS, DFS)
- **Large graphs** where memory is a concern
- **Most real-world applications**

## 3. Edge List

### Structure
```
[(0, 1), (0, 3), (1, 2), (1, 4), (2, 3), (2, 4)]
```

### Space Complexity
- **Space**: O(E) where E is number of edges
- Most memory efficient for very sparse graphs

### Time Complexity
| Operation | Complexity | Description |
|-----------|------------|-------------|
| Add Edge | O(1) | Append to list |
| Remove Edge | O(E) | Linear search in list |
| Check Edge | O(E) | Linear search in list |
| Get Neighbors | O(E) | Must scan entire list |
| Get Degree | O(E) | Must scan entire list |

### Advantages
✅ **Most memory efficient** - O(E) space
✅ **Simple for edge-focused algorithms** - Kruskal's MST
✅ **Easy to serialize** - Simple to save/load
✅ **Good for very sparse graphs** - Minimal overhead

### Disadvantages
❌ **Very slow vertex operations** - O(E) for most operations
❌ **Not suitable for traversal** - Poor for BFS/DFS
❌ **Duplicate edges possible** - Need additional checks
❌ **Limited functionality** - Hard to implement many algorithms

### Best Use Cases
- **Kruskal's MST algorithm**
- **Very sparse graphs**
- **Edge-focused problems**
- **Graph storage/transmission**

## 4. Comparison Summary

| Property | Adjacency Matrix | Adjacency List | Edge List |
|----------|------------------|----------------|-----------|
| Space | O(V²) | O(V + E) | O(E) |
| Add Edge | O(1) | O(1) | O(1) |
| Remove Edge | O(1) | O(degree) | O(E) |
| Check Edge | O(1) | O(degree) | O(E) |
| Get Neighbors | O(V) | O(degree) | O(E) |
| Get Degree | O(V) | O(1) | O(E) |
| Best for | Dense graphs | Sparse graphs | Edge algorithms |
| Implementation | Easy | Medium | Easy |

## Decision Guide

### Choose Adjacency Matrix when:
- Graph is dense (E > V²/4)
- You need frequent edge existence checks
- Graph size is small (V < 1000)
- Algorithm requires O(1) edge access
- Edge weights change frequently

### Choose Adjacency List when:
- Graph is sparse (E << V²)
- You need to traverse neighbors frequently
- Graph size is large (V > 1000)
- Memory is a concern
- Most operations are vertex-centric

### Choose Edge List when:
- Graph is extremely sparse
- Algorithm is edge-focused (like Kruskal's)
- You need to store/transmit graphs efficiently
- Vertex operations are rare

## Real-World Examples

### Social Networks
- **Type**: Sparse (average degree ~100)
- **Best**: Adjacency List
- **Reason**: Billions of users, but each user has limited connections

### Road Networks
- **Type**: Sparse to medium density
- **Best**: Adjacency List
- **Reason**: Cities have limited direct connections

### Computer Networks
- **Type**: Very sparse
- **Best**: Adjacency List
- **Reason**: Each computer connects to few others

### Complete Graphs
- **Type**: Dense
- **Best**: Adjacency Matrix
- **Reason**: All possible edges exist

### Small Algorithm Examples
- **Type**: Small (V < 50)
- **Best**: Adjacency Matrix
- **Reason**: Simplicity outweighs efficiency concerns

## Memory Usage Examples

For a graph with 10,000 vertices:

| Representation | 100 edges | 10,000 edges | 1,000,000 edges | 50,000,000 edges |
|----------------|-----------|--------------|-----------------|------------------|
| Matrix | 400 MB | 400 MB | 400 MB | 400 MB |
| List | 0.8 MB | 80 MB | 8 GB | 400 GB |
| Edge List | 0.8 MB | 80 MB | 8 GB | 400 GB |

## Implementation Tips

### Adjacency Matrix Optimization
```cpp
// Use bitset for unweighted graphs
vector<bitset<MAX_V>> adjMatrix;

// Use char instead of int for weights < 256
vector<vector<char>> adjMatrix;
```

### Adjacency List Optimization
```cpp
// Use vector instead of list for better cache locality
vector<vector<int>> adjList;

// Reserve space to avoid reallocations
adjList[v].reserve(estimated_degree);
```

### Hybrid Approach
```cpp
// Use matrix for small degree vertices, list for large
class HybridGraph {
    vector<vector<int>> list;
    vector<vector<int>> matrix;
    vector<bool> useMatrix;
};
```

## Conclusion

The choice of graph representation significantly impacts algorithm performance and memory usage. Consider:

1. **Graph density** (sparse vs dense)
2. **Common operations** (edge queries vs traversal)
3. **Graph size** (small vs large)
4. **Memory constraints**
5. **Implementation complexity**

For most real-world applications and interview problems, **Adjacency List** is the preferred choice due to its balance of efficiency and versatility.
