# EXPERIMENT 4: IMPLEMENT A* SEARCH ALGORITHM FOR A GRAPH

**Name:** SANJAY A
**Register Number:** 212225040367

## AIM

To implement the A* Search Algorithm for a graph using Python 3.

## ALGORITHM

**A* Search Algorithm**

1. Initialize the OPEN list.
2. Initialize the CLOSED list.
   - Put the starting node in the OPEN list. Its `f` value can be initialized to zero.
3. While the OPEN list is not empty:
   - a) Find the node with the lowest `f` value in the OPEN list and call it `q`.
   - b) Remove `q` from the OPEN list.
   - c) Generate the successors of `q` and set their parents to `q`.
   - d) For each successor:
     - i) If the successor is the goal node, stop the search.
     - ii) Otherwise, calculate both `g` and `h` values for the successor.

       `successor.g = q.g + distance between successor and q`

       `successor.h = distance from the successor to the goal`

       The heuristic value can be calculated using different methods, such as Manhattan, Diagonal and Euclidean heuristics.

       `successor.f = successor.g + successor.h`

     - iii) If a node with the same position as the successor exists in the OPEN list with a lower `f` value, skip the successor.
     - iv) If a node with the same position as the successor exists in the CLOSED list with a lower `f` value, skip the successor. Otherwise, add the successor to the OPEN list.
   - e) Add `q` to the CLOSED list.
4. End the while loop when the OPEN list becomes empty or the goal is found.

## PROGRAM

```python
def astar(graph, heuristic, start, goal):
    open_list = [(heuristic[start], 0, start, [start])]
    closed_list = set()

    while open_list:
        open_list.sort()
        f, g, current, path = open_list.pop(0)

        if current == goal:
            return path

        if current in closed_list:
            continue

        closed_list.add(current)

        for neighbor, cost in graph[current]:
            new_g = g + cost
            new_f = new_g + heuristic[neighbor]

            if neighbor not in closed_list:
                open_list.append(
                    (new_f, new_g, neighbor, path + [neighbor])
                )

    return None


# Read the number of nodes and edges
n, m = map(int, input().split())

graph = {}

# Initialize the graph
for _ in range(m):
    u, v, w = input().split()
    w = int(w)

    graph.setdefault(u, []).append((v, w))
    graph.setdefault(v, []).append((u, w))

# Read heuristic values
heuristic = {}

for _ in range(n):
    node, h = input().split()
    heuristic[node] = int(h)

# Read start and goal nodes
start = input().strip()
goal = input().strip()

path = astar(graph, heuristic, start, goal)

if path:
    print("Path found:", path)
else:
    print("No path found")
```

---

## SAMPLE GRAPH I

**Original Sample Graph I:**

![Sample Graph I](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/b1377c3f-011a-4c0f-a843-516842ae056a)

## SAMPLE INPUT I

```text
10 14
A B 6
A F 3
B D 2
B C 3
C D 1
C E 5
D E 8
E I 5
E J 5
F G 1
G I 3
I J 3
F H 7
I H 2
A 10
B 8
C 5
D 7
E 3
F 6
G 5
H 3
I 1
J 0
```

## SAMPLE OUTPUT I

```text
Path found: ['A', 'F', 'G', 'I', 'J']
```

---

## SAMPLE GRAPH II

**Original Sample Graph II:**

![Sample Graph II](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/acbb09cb-ed39-48e5-a59b-2f8d61b978a3)

## SAMPLE INPUT II

```text
6 6
A B 2
B C 1
A E 3
B G 9
E D 6
D G 1
A 11
B 6
C 99
E 7
D 1
G 0
```

## SAMPLE OUTPUT II

```text
Path found: ['A', 'E', 'D', 'G']
```

---

## YOUR INPUT

# EXPERIMENT 4: IMPLEMENT A* SEARCH ALGORITHM FOR A GRAPH

**Name:** K RAGAPRIYAN
**Register Number:** 212225040323

## AIM

To implement the A* Search Algorithm for a graph using Python 3.

## ALGORITHM

**A* Search Algorithm**

1. Initialize the OPEN list.
2. Initialize the CLOSED list.
   - Put the starting node in the OPEN list. Its `f` value can be initialized to zero.
3. While the OPEN list is not empty:
   - a) Find the node with the lowest `f` value in the OPEN list and call it `q`.
   - b) Remove `q` from the OPEN list.
   - c) Generate the successors of `q` and set their parents to `q`.
   - d) For each successor:
     - i) If the successor is the goal node, stop the search.
     - ii) Otherwise, calculate both `g` and `h` values for the successor.

       `successor.g = q.g + distance between successor and q`

       `successor.h = distance from the successor to the goal`

       The heuristic value can be calculated using different methods, such as Manhattan, Diagonal and Euclidean heuristics.

       `successor.f = successor.g + successor.h`

     - iii) If a node with the same position as the successor exists in the OPEN list with a lower `f` value, skip the successor.
     - iv) If a node with the same position as the successor exists in the CLOSED list with a lower `f` value, skip the successor. Otherwise, add the successor to the OPEN list.
   - e) Add `q` to the CLOSED list.
4. End the while loop when the OPEN list becomes empty or the goal is found.

## PROGRAM

```python
def astar(graph, heuristic, start, goal):
    open_list = [(heuristic[start], 0, start, [start])]
    closed_list = set()

    while open_list:
        open_list.sort()
        f, g, current, path = open_list.pop(0)

        if current == goal:
            return path

        if current in closed_list:
            continue

        closed_list.add(current)

        for neighbor, cost in graph[current]:
            new_g = g + cost
            new_f = new_g + heuristic[neighbor]

            if neighbor not in closed_list:
                open_list.append(
                    (new_f, new_g, neighbor, path + [neighbor])
                )

    return None


# Read the number of nodes and edges
n, m = map(int, input().split())

graph = {}

# Initialize the graph
for _ in range(m):
    u, v, w = input().split()
    w = int(w)

    graph.setdefault(u, []).append((v, w))
    graph.setdefault(v, []).append((u, w))

# Read heuristic values
heuristic = {}

for _ in range(n):
    node, h = input().split()
    heuristic[node] = int(h)

# Read start and goal nodes
start = input().strip()
goal = input().strip()

path = astar(graph, heuristic, start, goal)

if path:
    print("Path found:", path)
else:
    print("No path found")
```

---

## SAMPLE GRAPH I

**Original Sample Graph I:**

![Sample Graph I](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/b1377c3f-011a-4c0f-a843-516842ae056a)

## SAMPLE INPUT I

```text
10 14
A B 6
A F 3
B D 2
B C 3
C D 1
C E 5
D E 8
E I 5
E J 5
F G 1
G I 3
I J 3
F H 7
I H 2
A 10
B 8
C 5
D 7
E 3
F 6
G 5
H 3
I 1
J 0
```

## SAMPLE OUTPUT I

```text
Path found: ['A', 'F', 'G', 'I', 'J']
```

---

## SAMPLE GRAPH II

**Original Sample Graph II:**

![Sample Graph II](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/acbb09cb-ed39-48e5-a59b-2f8d61b978a3)

## SAMPLE INPUT II

```text
6 6
A B 2
B C 1
A E 3
B G 9
E D 6
D G 1
A 11
B 6
C 99
E 7
D 1
G 0
```

## SAMPLE OUTPUT II

```text
Path found: ['A', 'E', 'D', 'G']
```

---

## YOUR INPUT

<img width="477" height="490" alt="image" src="https://github.com/user-attachments/assets/d7ff45c6-5963-42b3-ace8-42ccf12c170b" />


## YOUR OUTPUT

<img width="476" height="47" alt="image" src="https://github.com/user-attachments/assets/7b441a3c-d4ca-459f-8c66-36dbbf047005" />

## RESULT

Thus, the A* Search Algorithm for a graph was successfully implemented using Python 3, and the shortest path was obtained for the given sample graphs and test cases.



## RESULT

Thus, the A* Search Algorithm for a graph was successfully implemented using Python 3, and the shortest path was obtained for the given sample graphs and test cases.
