# CS213 Object-Oriented Programming - Assignment 2

A collection of C++ utility programs and simulations demonstrating object-oriented principles, STL containers (`vector`, `map`, `set`), and file processing.

## 🏫 Project Details

* **Course:** CS213 - Object Oriented Programming
* **Institution:** Faculty of Computers and Artificial Intelligence, Cairo University (FCAI)
* **Supervision:** Dr. Mohammed El-Ramly

## 🛠️ Included Applications

### 1. Conway's Game of Life (`GameOfLife.cpp`)

An interactive CLI implementation of the famous cellular automaton devised by John Horton Conway.

* **Key Features:**
  * **Interactive Grid:** Users can navigate the grid and manually toggle cells to create initial patterns.
  * **Simulation Rules:**
    * **Under/Overpopulation:** Live cells with < 2 or > 3 neighbors die.
    * **Survival:** Live cells with 2 or 3 neighbors survive.
    * **Reproduction:** Dead cells with exactly 3 neighbors become alive.
  * **Controls:**
    * `WASD`: Move cursor.
    * `SPACE`: Toggle cell state (Alive/Dead).
    * `ENTER`: Start simulation.

### 2. Task Manager Simulator (`TaskManager.cpp`)

A Windows-based CLI tool that fetches currently running system processes and allows sorting and analysis.

* **Key Features:**
  * **Live Data:** Fetches real-time process data using the Windows `tasklist` command.
  * **Data Parsing:** Uses Regex to parse Process Name, PID, Session Name, Session #, and Memory Usage.
  * **Sorting Options:**
    * (A) Sort by Name (Alphabetical).
    * (B) Sort by PID (Process ID).
    * (C) Sort by Memory Usage.

### 3. StringSet & Document Similarity (`StringSet.cpp`)

A tool for performing set operations on strings and calculating the similarity between text documents.

* **Key Features:**
  * **Input Handling:** Supports loading strings from files or direct input.
  * **Set Operations:**
    * **Union (`+`):** Combines two sets of unique words.
    * **Intersection (`*`):** Finds common words between two sets.
  * **Similarity Metric:** Computes the cosine similarity between two documents based on word overlap.

### 4. Word Frequency Counter (`WordFrequencyCounter.cpp`)

A text analysis tool that counts the occurrence of every word in a file.

* **Key Features:**
  * **Case Insensitive:** Treating "Word" and "word" as identical.
  * **Sanitization:** Automatically strips punctuation (keeping hyphens) from words.
  * **Output:** Displays a list of unique words and their frequency counts.

## 🚀 Compilation & Usage

### Prerequisites

* A C++ Compiler (g++ recommended).
* **Operating System:** Windows is required for `TaskManager.cpp` (due to `tasklist` command) and `GameOfLife.cpp` (due to `conio.h` and `cls`).

### Compile Commands

```bash
# Compile Game of Life
g++ GameOfLife.cpp -o GameOfLife

# Compile Task Manager
g++ TaskManager.cpp -o TaskManager

# Compile StringSet
g++ StringSet.cpp -o StringSet

# Compile Word Counter
g++ WordFrequencyCounter.cpp -o WordCounter
```

```bash
./GameOfLife
./TaskManager
./StringSet
./WordCounter
```

## 👥 Credits

### Developed By

* Abdallah Mohamed
* Loai Walid Hataba
