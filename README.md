# N-Queens Puzzle – Genetic Algorithm & Wisdom of Crowds

## Project Overview

This project explores an artificial intelligence-based approach to solving the N-Queens Puzzle using a traditional Genetic Algorithm (GA) and a hybrid Genetic Algorithm enhanced with Wisdom of Crowds (GA + WoC).

The project evaluates the effectiveness of evolutionary optimization techniques in solving combinatorial problems while comparing convergence speed, execution time, fitness scores, and solution stability across different chessboard sizes.

An interactive Python-based graphical user interface allows users to configure algorithm parameters, visualize queen placements, monitor fitness progression, and compare algorithm performance.

## Project Objectives

- Implement a Genetic Algorithm to solve the N-Queens Puzzle.
- Enhance the Genetic Algorithm using Wisdom of Crowds.
- Compare Ordered Crossover (OX) and Partially Ordered Crossover (POX).
- Evaluate convergence speed, runtime, and solution quality.
- Visualize chessboard configurations and fitness progression.
- Analyze algorithm scalability across different board sizes.

## Problem Statement

The N-Queens Puzzle is a combinatorial optimization problem that involves placing N queens on an N × N chessboard such that no two queens attack each other.

A valid solution must satisfy the following constraints:

- No two queens occupy the same row.
- No two queens occupy the same column.
- No two queens occupy the same diagonal.

As the board size increases, the search space becomes significantly larger, making evolutionary optimization techniques useful for finding high-quality solutions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core algorithm implementation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization and performance graphs |
| Tkinter | Interactive graphical user interface |
| Jupyter Notebook | Development and experimentation |
| CSV | Experimental result export |

## Algorithm Methodology

### 1. Genetic Algorithm (GA)

The Genetic Algorithm uses evolutionary principles to improve candidate solutions across multiple generations.

The implementation includes:

- Random population initialization
- Permutation-based chromosome representation
- Fitness evaluation
- Roulette-wheel selection
- Ordered Crossover (OX)
- Partially Ordered Crossover (POX)
- Swap mutation
- Early stopping and convergence monitoring

### 2. Wisdom of Crowds (WoC)

The Wisdom of Crowds approach enhances the Genetic Algorithm by utilizing information from top-performing candidate solutions.

The hybrid approach incorporates:

- Top-K elite solution selection
- Identification of promising solution patterns
- Elite-based recombination
- Population diversity monitoring
- Controlled population reseeding

The objective is to improve convergence and reduce premature stagnation while maintaining solution quality.

## Algorithm Workflow

1. Configure the chessboard size and algorithm parameters.
2. Generate an initial population of candidate solutions.
3. Evaluate the fitness of each candidate.
4. Select suitable parent chromosomes.
5. Apply crossover and mutation.
6. Apply Wisdom of Crowds when enabled.
7. Evaluate the updated population.
8. Repeat until a conflict-free solution or stopping condition is reached.
9. Visualize the best solution and export experimental results.

## Fitness Function

The fitness function evaluates the number of non-attacking queen pairs.

Maximum possible fitness:

Fmax = N(N - 1) / 2

A solution achieves maximum fitness when no two queens attack each other.

| Board Size | Maximum Fitness |
|---|---:|
| 8 | 28 |
| 12 | 66 |
| 16 | 120 |
| 20 | 190 |
| 22 | 231 |
| 25 | 300 |
| 30 | 435 |

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Tested Board Sizes | 8, 12, 16, 20, 22, 25, 30 |
| Population Size | 100–200 |
| Maximum Generations | 200 |
| Mutation Rates | 0.01 and 0.05 |
| Crossover Methods | Ordered and Partially Ordered |
| WoC Elite Count | 5 |
| Early Stopping Patience | 30 |

## Experimental Results

The following results are reported in the academic project documentation.

| Board Size | Algorithm | Best Fitness | Generations |
|---|---|---:|---:|
| 12 | GA | 66/66 | 85 |
| 12 | GA + WoC | 66/66 | 74 |
| 30 | GA | 429/435 | 200 |
| 30 | GA + WoC | 430/435 | 200 |

### Key Findings

- Both algorithms achieved maximum fitness for the 12-Queens configuration shown above.
- GA + WoC reached the optimal 12-Queens solution in approximately 12.9% fewer generations in the reported comparison.
- For the 30-Queens configuration, GA + WoC achieved a slightly higher fitness score than traditional GA.
- Neither algorithm reached the theoretical maximum fitness for the reported 30-Queens runs.
- Performance varies depending on population size, mutation rate, crossover strategy, and random initialization.

## Interactive Visualization

The graphical user interface supports:

- Configurable chessboard size
- Population size adjustment
- Generation limit configuration
- Mutation rate selection
- Crossover method selection
- Wisdom of Crowds configuration
- Chessboard visualization
- Fitness progression graphs
- Execution logs
- CSV result export

## Repository Structure

```text
N-Queens-Puzzle-Genetic-Algorithm-and-Wisdom-of-Crowds/
├── N_Queens_Optimization.ipynb
├── N_Queens_Visualization.ipynb
├── N_Queens_Project_Report.pdf
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### Prerequisites

- Python 3
- pip
- Jupyter Notebook
- Tkinter support
- A local desktop environment

### Step 1: Clone the Repository

```bash
git clone https://github.com/priyankamore02/N-Queens-Puzzle-Genetic-Algorithm-and-Wisdom-of-Crowds.git
```

Alternatively, download the repository using GitHub's Download ZIP option.

### Step 2: Navigate to the Project Directory

```bash
cd N-Queens-Puzzle-Genetic-Algorithm-and-Wisdom-of-Crowds
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

For macOS or Linux:

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the Project

Open `N_Queens_Optimization.ipynb` and execute the notebook cells.

The interactive Tkinter interface should open in a separate desktop window.

The `N_Queens_Visualization.ipynb` notebook is also included as an original project component and contains overlapping optimization and visualization functionality.

Configure the desired parameters and run the algorithm to observe the generated solutions.

## Dataset Requirements

No external dataset is required.

The project generates candidate chessboard configurations internally based on the selected board size and algorithm parameters.

## Project Documentation

The complete academic project report includes the problem statement, algorithm methodology, experimental configuration, performance comparisons, visualization results, and conclusions.

[View Project Report](N_Queens_Project_Report.pdf)

## Limitations

- Computational requirements increase for larger chessboard sizes.
- Algorithm performance depends on parameter selection.
- Random initialization may produce different results across executions.
- Optimal solutions are not guaranteed within the specified generation limit.
- The Tkinter interface requires a local graphical environment and cannot execute directly on GitHub.

## Future Enhancements

- Adaptive mutation and crossover rates
- Multi-population evolutionary algorithms
- Parallel processing and GPU acceleration
- Improved population diversity strategies
- Extension to Sudoku, graph coloring, and scheduling problems

## Academic Information

**Priyanka Sharadchandra More**

Master of Science in Computer Science  
University of Louisville, Kentucky, USA

[GitHub Profile](https://github.com/priyankamore02)

## Project Status

Academic project implementation and documentation completed.

Fresh-environment execution and dependency compatibility verification are pending.

## Disclaimer

This project was developed for academic and educational purposes to explore evolutionary computing, artificial intelligence, and combinatorial optimization.
