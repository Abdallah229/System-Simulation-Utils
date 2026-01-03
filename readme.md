# System-Simulation-Utils

A versatile C++ collection featuring system monitoring tools, cellular automata simulations, and text processing utilities. This project demonstrates object-oriented design patterns, STL container usage, and system-level interactions.

## 📂 Repository Contents

This repository contains four distinct CLI (Command Line Interface) applications:

### 1. Game of Life Simulator

An interactive implementation of Conway's Game of Life.

* **Core Logic:** Simulates cellular automation where cells live, die, or reproduce based on neighbor count (Underpopulation < 2, Overpopulation > 3, Reproduction = 3).
* **Interactive Mode:** Allows users to manually toggle cells using a cursor (`WASD` + `SPACE`) before starting the simulation.
* **Visualization:** Uses console manipulation to render the grid and frame updates dynamically.

### 2. Task Manager CLI

A system utility that interfaces with Windows processes.

* **Process Fetching:** Captures real-time process data (PID, Session Name, Memory Usage) using the Windows `tasklist` command.
* **Sorting Algorithms:** Includes custom sorting options to view processes by Name, PID, or Memory Usage.
* **Data Parsing:** Utilizes Regex to parse raw system output into structured C++ objects.

### 3. String & Document Utils

A mathematical set-theory tool applied to text documents.

* **Set Operations:** Performs **Union** (`+`) and **Intersection** (`*`) on sets of words from different documents.
* **Similarity Analysis:** Calculates the Jaccard/Cosine-style similarity between two text files based on word overlap.
* **File Parsing:** automatically tokenizes text and removes duplicates.

### 4. Word Frequency Analyzer

A text analysis tool for file statistics.

* **Sanitization:** Automatically strips punctuation (preserving hyphens) and normalizes text to lowercase.
* **Frequency Mapping:** specific logic to count and report the occurrence of every unique word in a target file.

---

### Build Commands (g++)

**1. Game of Life:**

```bash
g++ GameOfLife.cpp -o game_of_life
```

**2. Task Manager:**

```bash
g++ TaskManager.cpp -o task_manager
```

**3. String Utilities:**

```bash
g++ StringSet.cpp -o string_utils
```

**4. Word Frequency:**

```bash
g++ WordFrequency.cpp -o word_freq
```
