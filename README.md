### AI-ALL-LAB-CODES

## EXPERIMENT 1
```
import random
random.seed(1)
class MedicinePrescribingAgent:

  def __init__(self):
      self.performance = 0
      self.rooms = ["Room1", "Room2"]
      self.current_room = random.choice(self.rooms)

  def sense_environment(self):
      return round(random.uniform(97, 102), 1)

  def prescribe_medicine(self, temperature):
      if temperature > 98.5:
          print(f"Patient in {self.current_room} has fever ({temperature}°F). Prescribing medicine.")
          self.performance += 10
      else:
          print(f"Patient in {self.current_room} is healthy ({temperature}°F). No medicine required.")

  def move_to_other_room(self):
      other_room = [r for r in self.rooms if r != self.current_room][0]
      print(f"Moving from {self.current_room} to {other_room}.")
      self.current_room = other_room
      self.performance -= 1

  def run_agent(self, cycles=6):
      for _ in range(cycles):
          temp = self.sense_environment()
          self.prescribe_medicine(temp)
          self.move_to_other_room()
          print(f"Current Performance: {self.performance}\n")

agent = MedicinePrescribingAgent()
agent.run_agent()
print("Final Performance Score:", agent.performance)
```

## EXPERIMENT 2
```
from collections import defaultdict
def dfs(graph,start,visited,path):
    path.append(start)
    visited[start]=True
    for neighbour in graph[start]:
        if visited[neighbour]==False:
            dfs(graph,neighbour,visited,path)
            visited[neighbour]=True
    return path
graph=defaultdict(list)
n,e=map(int,input().split())
for i in range(e):
    u,v=map(str,input().split())
    graph[u].append(v)
    graph[v].append(u)
start='A'
visited=defaultdict(bool)
path=[]
traversedpath=dfs(graph,start,visited,path)
print(traversedpath)
```

## EXPERIMENT 3
```
from collections import deque
from collections import defaultdict

def bfs(graph,start,visited,path):
    queue = deque()
    path.append(start)
    queue.append(start)
    visited[start] = True
    while len(queue) != 0:
        tmpnode = queue.popleft()
        for neighbour in graph[tmpnode]:
            if visited[neighbour] == False:
                path.append(neighbour)
                queue.append(neighbour)
                visited[neighbour] = True
    return path

graph = defaultdict(list)
v,e = map(int,input().split())
for i in range(e):
    u,v = map(str,input().split())
    graph[u].append(v)
    graph[v].append(u)

if '0' in graph:
    start = '0'
else:
    start = 'A'
path = []
visited = defaultdict(bool)
traversedpath = bfs(graph,start,visited,path)
print(traversedpath)
```

## EXPERIMENT 4
```
import heapq

def a_star(graph, heuristic, start, goal):
    open_list = []
    heapq.heappush(open_list, (0, start))

    g_cost = {node: float('inf') for node in graph}
    g_cost[start] = 0

    parent = {start: None}

    while open_list:
        current_f, current = heapq.heappop(open_list)

        if current == goal:
            path = []
            while current:
                path.append(current)
                current = parent[current]
            return path[::-1], g_cost[goal]

        for neighbor, cost in graph[current].items():
            new_g = g_cost[current] + cost

            if new_g < g_cost[neighbor]:
                g_cost[neighbor] = new_g
                f_cost = new_g + heuristic[neighbor]
                heapq.heappush(open_list, (f_cost, neighbor))
                parent[neighbor] = current

    return None, float('inf')


# 🔹 INPUT
n, e = map(int, input().split())

graph = {}

# Read edges
for _ in range(e):
    u, v, cost = input().split()
    cost = int(cost)

    if u not in graph:
        graph[u] = {}
    if v not in graph:
        graph[v] = {}

    graph[u][v] = cost

# Read heuristic
heuristic = {}
for _ in range(n):
    node, h = input().split()
    heuristic[node] = int(h)

# 🔹 Start and Goal (you can change if needed)
start = input("Enter start node: ")
goal = input("Enter goal node: ")

# 🔹 RUN
path, cost = a_star(graph, heuristic, start, goal)

# 🔹 OUTPUT15 
if path:
    print("Shortest Path:", " -> ".join(path))
    print("Total Cost:", cost)
else:
    print("No path found")
```

## EXPERIMENT 5
```
import random
import string

def fitness(candidate, target):
    return sum(abs(ord(candidate[i]) - ord(target[i])) for i in range(len(target)))

def mutate(parent):
    idx = random.randrange(len(parent))
    new_char = random.choice(string.printable[:95])
    return parent[:idx] + new_char + parent[idx + 1:]

def hill_climb(target):
    current = ''.join(random.choice(string.printable[:95]) for _ in range(len(target)))
    current_score = fitness(current, target)
    while True:
        neighbor = mutate(current)
        neighbor_score = fitness(neighbor, target)
        if neighbor_score <= current_score:
            current, current_score = neighbor, neighbor_score
            print(f"Score: {current_score} Solution : {current}")
        if current_score == 0:
            break
    return current

target_string = "Artificial Intelligence"
solution = hill_climb(target_string)
print("\nFinal Solution:", solution)

```

## ECPERIMENT 6
```
import math

# Display the board
def print_board(board):
    print("\n")
    for i in range(3):
        print(board[3 * i], board[3 * i + 1], board[3 * i + 2])
    print("\n")

# Check if a player has won
def check_winner(board, player):
    win_states = [
        [0,1,2], [3,4,5], [6,7,8],  # Rows
        [0,3,6], [1,4,7], [2,5,8],  # Columns
        [0,4,8], [2,4,6]            # Diagonals
    ]
    return any(all(board[pos] == player for pos in state) for state in win_states)

# Check for draw
def is_draw(board):
    return all(cell != "_" for cell in board)

# Minimax algorithm
def minimax(board, depth, is_maximizing):
    if check_winner(board, "O"):
        return 1
    if check_winner(board, "X"):
        return -1
    if is_draw(board):
        return 0

    if is_maximizing:
        best_score = -math.inf
        for i in range(9):
            if board[i] == "_":
                board[i] = "O"
                score = minimax(board, depth + 1, False)
                board[i] = "_"
                best_score = max(best_score, score)
        return best_score
    else:
        best_score = math.inf
        for i in range(9):
            if board[i] == "_":
                board[i] = "X"
                score = minimax(board, depth + 1, True)
                board[i] = "_"
                best_score = min(best_score, score)
        return best_score

# Best move for AI
def ai_move(board):
    best_score = -math.inf
    move = -1

    for i in range(9):
        if board[i] == "_":
            board[i] = "O"
            score = minimax(board, 0, False)
            board[i] = "_"
            if score > best_score:
                best_score = score
                move = i

    board[move] = "O"

# Main game loop
def play_game():
    board = ["_"] * 9
    print("TIC-TAC-TOE GAME")
    print("You are X, computer is O")
    print_board(board)

    while True:
        # Player move
        user = int(input("Enter position (0-8): "))
        if board[user] != "_":
            print("Invalid move! Try again.")
            continue

        board[user] = "X"
        print_board(board)

        if check_winner(board, "X"):
            print("You Win!")
            break
        if is_draw(board):
            print("It's a Draw!")
            break

        # AI Move
        print("Computer thinking...")
        ai_move(board)
        print_board(board)

        if check_winner(board, "O"):
            print("Computer Wins!")
            break
        if is_draw(board):
            print("It's a Draw!")
            break

# Run the game
play_game()

```

## EXPERIMENT 7
```
import math

# Print the board in 3x3 format
def print_board(board):
    print("\n")
    for i in range(3):
        print(board[3*i], board[3*i+1], board[3*i+2])
    print("\n")

# Check winner
def check_winner(board, player):
    win_states = [
        [0,1,2], [3,4,5], [6,7,8],      # Rows
        [0,3,6], [1,4,7], [2,5,8],      # Columns
        [0,4,8], [2,4,6]                # Diagonals
    ]
    return any(all(board[pos] == player for pos in state) for state in win_states)

# Check draw
def is_draw(board):
    return all(cell != "_" for cell in board)


#   MINIMAX + ALPHA-BETA
def minimax(board, depth, alpha, beta, is_maximizing):

    # Terminal conditions
    if check_winner(board, "O"):
        return 1
    if check_winner(board, "X"):
        return -1
    if is_draw(board):
        return 0

    # Maximizing player (AI = O)
    if is_maximizing:
        best_score = -math.inf

        for i in range(9):
            if board[i] == "_":
                board[i] = "O"
                score = minimax(board, depth + 1, alpha, beta, False)
                board[i] = "_"

                best_score = max(best_score, score)
                alpha = max(alpha, score)

                if beta <= alpha:
                    break  # Beta cutoff

        return best_score

    # Minimizing player (Human = X)
    else:
        best_score = math.inf

        for i in range(9):
            if board[i] == "_":
                board[i] = "X"
                score = minimax(board, depth + 1, alpha, beta, True)
                board[i] = "_"

                best_score = min(best_score, score)
                beta = min(beta, score)

                if beta <= alpha:
                    break  # Alpha cutoff

        return best_score

# Choose best AI move
def ai_move(board):
    best_score = -math.inf
    move = -1

    for i in range(9):
        if board[i] == "_":
            board[i] = "O"
            score = minimax(board, 0, -math.inf, math.inf, False)
            board[i] = "_"

            if score > best_score:
                best_score = score
                move = i

    board[move] = "O"

#     GAME LOOP
def play_game():
    board = ["_"] * 9

    print("TIC-TAC-TOE with Alpha-Beta Pruning")
    print("You are X, Computer is O")
    print_board(board)

    while True:
        # Human turn
        try:
            user = int(input("Enter your move (0-8): "))
        except:
            print("Invalid input! Enter a number between 0 and 8.")
            continue

        if user < 0 or user > 8 or board[user] != "_":
            print("Invalid move! Try again.")
            continue

        board[user] = "X"
        print_board(board)

        if check_winner(board, "X"):
            print(" You Win!")
            break
        if is_draw(board):
            print(" It's a Draw!")
            break

        # AI turn
        print("Computer thinking...")
        ai_move(board)
        print_board(board)

        if check_winner(board, "O"):
            print(" Computer Wins!")
            break
        if is_draw(board):
            print(" It's a Draw!")
            break

# Run the game
play_game()

```

## EXPERIMENT 8
```
import itertools

def solve_cryptarithmetic(addends, result, find_all=False, verbose=False):
    words = addends + [result]

    # Extract all unique letters
    letters = []
    for w in words:
        for ch in w:
            if ch not in letters:
                letters.append(ch)

    if len(letters) > 10:
        raise ValueError("Too many letters. Max 10 allowed.")

    # Leading letters cannot be zero
    leading = {w[0] for w in words}

    def word_value(word, mapping):
        val = 0
        for c in word:
            val = val * 10 + mapping[c]
        return val

    solutions = []

    for perm in itertools.permutations(range(10), len(letters)):
        mapping = dict(zip(letters, perm))

        # Leading zero check
        if any(mapping[ch] == 0 for ch in leading):
            continue

        # Compute values
        add_sum = sum(word_value(w, mapping) for w in addends)
        result_val = word_value(result, mapping)

        if add_sum == result_val:
            solutions.append(mapping.copy())
            if not find_all:
                return mapping

    return solutions if find_all else (solutions[0] if solutions else None)

if __name__ == "__main__":
    addends = ["BASE", "BALL"]
    result = "GAMES"

    solution = solve_cryptarithmetic(addends, result)

    if solution:
        print("\nSolution Found:")
        for k in sorted(solution):
            print(f"{k} -> {solution[k]}")

        def num(word):
            return int("".join(str(solution[ch]) for ch in word))

        print("\nCheck:")
        print(f"{addends[0]} ({num(addends[0])})")
        print(f"+ {addends[1]} ({num(addends[1])})")
        print(f"= {result} ({num(result)})")

    else:
        print("No solution found.")

```

## EXPERIMENT 9
```
wumpus = [
    ["Safe","Breeze","PIT","Breeze"],
    ["Smell","Safe","Breeze","Safe"],
    ["WUMPUS","GOLD","PIT","Breeze"],
    ["Smell","Safe","Breeze","PIT"]
]

# -------- INITIAL VARIABLES --------
row, column = 0, 0   # starting position
arrow = True         # player has arrow
player = True        # game loop
score = 0            # initial score

while player:
    choice = input("press u to move up\npress d to move down\npress l to move left\npress r to move right\n")

    if choice == "u":
        if row != 0:
            row -= 1
        else:
            print("move denied")

    elif choice == "d":
        if row != 3:
            row += 1
        else:
            print("move denied")

    elif choice == "l":
        if column != 0:
            column -= 1
        else:
            print("move denied")

    elif choice == "r":
        if column != 3:
            column += 1
        else:
            print("move denied")

    else:
        print("invalid input")

    print("current location:", wumpus[row][column], "\n")

    # -------- ARROW LOGIC --------
    if wumpus[row][column] == "Smell" and arrow:
        arrow_choice = input("throw arrow? (y/n): ")

        if arrow_choice == "y":
            direction = input("u/d/l/r: ")

            if direction == "u" and row > 0:
                target = (row-1, column)
            elif direction == "d" and row < 3:
                target = (row+1, column)
            elif direction == "l" and column > 0:
                target = (row, column-1)
            elif direction == "r" and column < 3:
                target = (row, column+1)
            else:
                print("invalid direction")
                target = None

            if target and wumpus[target[0]][target[1]] == "WUMPUS":
                print(" Wumpus killed!")
                score += 1000
                wumpus[target[0]][target[1]] = "Safe"
            else:
                print("arrow wasted...")
                score -= 10

            arrow = False
            print("score:", score)

    # -------- GAME CONDITIONS --------
    if wumpus[row][column] == "WUMPUS":
        score -= 1000
        print(" Wumpus here! You died.")
        print("Score:", score)
        break

    if wumpus[row][column] == "GOLD":
        #  YOUR MISSING PART
        score += 1000
        print(" GOLD FOUND! You win!")
        print("Final Score:", score)
        break

    if wumpus[row][column] == "PIT":
        score -= 1000
        print(" Fell into PIT!")
        print("Score:", score)
        break

```

## EXPERIMENT 10
```
# -------- GOAL TEST --------
def is_goal_state(current_state, goal_state):
    return current_state == goal_state


# -------- APPLY ACTION --------
def apply_action(current_state, action_effect):
    new_state = current_state.copy()
    new_state.update(action_effect)
    return new_state


# -------- CHECK PRECONDITION --------
def is_applicable(current_state, precondition):
    return all(current_state.get(k) == v for k, v in precondition.items())


# -------- FIND PLAN (BFS) --------
def find_plan(initial_state, goal_state, actions):
    queue = [(initial_state, [])]   # (state, plan)
    visited = set()

    while queue:
        current_state, plan = queue.pop(0)

        # Goal check
        if is_goal_state(current_state, goal_state):
            return plan

        state_tuple = tuple(current_state.items())
        if state_tuple in visited:
            continue
        visited.add(state_tuple)

        # Try all actions
        for action in actions:
            if is_applicable(current_state, actions[action]['precondition']):
                next_state = apply_action(current_state, actions[action]['effect'])
                queue.append((next_state, plan + [action]))

    return None


# EXAMPLE 1

initial_state1 = {'A': 'Table', 'B': 'Table'}
goal_state1 = {'A': 'B', 'B': 'Table'}

actions1 = {
    'move_A_to_B': {'precondition': {'A': 'Table', 'B': 'Table'}, 'effect': {'A': 'B'}},
    'move_B_to_Table': {'precondition': {'A': 'Table', 'B': 'B'}, 'effect': {'B': 'Table'}}
}

plan1 = find_plan(initial_state1, goal_state1, actions1)
print("Example 1 Output:", plan1)



# EXAMPLE 2
initial_state2 = {'A': 'Table', 'B': 'Table', 'C': 'Table'}
goal_state2 = {'A': 'B', 'B': 'C', 'C': 'Table'}

actions2 = {
    'move_A_to_B': {'precondition': {'A': 'Table', 'B': 'Table'}, 'effect': {'A': 'B'}},
    'move_B_to_C': {'precondition': {'A': 'B', 'B': 'Table', 'C': 'Table'}, 'effect': {'B': 'C'}},
    'move_C_to_Table': {'precondition': {'A': 'B', 'B': 'C', 'C': 'C'}, 'effect': {'C': 'Table'}}
}

plan2 = find_plan(initial_state2, goal_state2, actions2)
print("Example 2 Output:", plan2)


#  EXAMPLE 3 (Goal already reached)

initial_state3 = {'A': 'Table', 'B': 'Table'}
goal_state3 = {'A': 'Table', 'B': 'Table'}

actions3 = {
    'move_A_to_B': {'precondition': {'A': 'Table', 'B': 'Table'}, 'effect': {'A': 'B'}}
}

plan3 = find_plan(initial_state3, goal_state3, actions3)
print("Example 3 Output:", plan3)

```
