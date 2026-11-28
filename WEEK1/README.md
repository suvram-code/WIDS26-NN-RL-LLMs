# Week 1 — Python Foundations 🐍

## Introduction

Welcome to Week 1 of our MarI/O project!

Before we start building neural networks and evolutionary algorithms, we need to become comfortable with Python.

Our eventual goal is to build an AI agent that learns to play Super Mario through neuroevolution. Python will be our primary implementation language.

We don't expect you to master the entire language. Instead, we'll focus on the concepts that we'll actually use throughout the project.

**Expected time commitment:** 15–25 hours  
**Prerequisites:** None. This week assumes no prior Python experience.

---

# Part 1 — Learning Resources

Use the following resources in order. Don't just watch the tutorials; write and execute the code yourself.

## 1. Python Basics

**Topics to cover:**
- Variables and data types
- Integers, floats, strings and booleans
- Input and output
- Type conversion
- Operators
- String formatting (f-strings)

**Tutorials:**

1. [CS50P — Lecture 0: Functions and Variables](https://www.youtube.com/watch?v=JP7ITIXGpHk)
2. [Official Python Tutorial — An Informal Introduction](https://docs.python.org/3/tutorial/introduction.html)

**Practice:** Write small programs involving arithmetic, string manipulation and user input.

## 2. Control Flow

**Topics to cover:**
- if, elif and else
- for loops
- while loops
- break and continue
- Nested loops
- Boolean expressions

**Tutorials:**

1. [CS50P — Lecture 1: Conditionals](https://cs50.harvard.edu/python/2022/weeks/1/)
2. [Python Documentation — More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)

**Practice:** Implement number guessing games, pattern generation and basic simulations.

## 3. Python Data Structures

**Topics to cover:**
- Lists
- Tuples
- Dictionaries
- Sets
- Nested data structures
- List and dictionary comprehensions
- Sorting and iteration

**Tutorials:**

1. [Python Documentation — Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
2. [CS50P — Lecture 4: Libraries](https://cs50.harvard.edu/python/2022/weeks/4/)

**Practice:** Work with collections of objects, maintain records and perform operations on nested lists and dictionaries.

Pay particular attention to lists and dictionaries. We'll use them extensively when representing neural networks and their connections.

## 4. Functions and Modular Programming

**Topics to cover:**
- Defining functions
- Arguments and parameters
- Return values
- Default arguments
- Variable scope
- Lambda functions (basic understanding)
- Modules and imports

**Tutorials:**

1. [CS50P — Lecture 0](https://cs50.harvard.edu/python/2022/weeks/0/)
2. [Python Documentation — Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)

**Practice:** Take a large program and divide it into smaller, reusable functions.

## 5. Object-Oriented Programming

**Topics to cover:**
- Classes and objects
- Constructors (`__init__`)
- Instance variables
- Methods
- Encapsulation
- Basic inheritance
- Composition

**Tutorials:**

1. [CS50P — Lecture 8: Object-Oriented Programming](https://cs50.harvard.edu/python/2022/weeks/8/)
2. [Python Documentation — Classes](https://docs.python.org/3/tutorial/classes.html)

**Practice:** Implement classes representing students, bank accounts, and other simple entities.

OOP will be important when we eventually implement individuals, genomes, neural networks and agents.

## 6. Randomness and File Handling

**Topics to cover:**
- Python's `random` module
- Random integers and floating-point numbers
- Random selection
- Shuffling
- Reading and writing files
- JSON serialization and deserialization
- Exception handling

**Tutorials:**

1. [Python Random Module](https://docs.python.org/3/library/random.html)
2. [Python File Handling](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
3. [Python JSON Module](https://docs.python.org/3/library/json.html)
4. [CS50P — Lecture 6: File I/O](https://cs50.harvard.edu/python/2022/weeks/6/)

Randomness is particularly important because genetic algorithms rely on random initialization, selection, crossover and mutation.

---

# Part 2 — Additional Practice Resources

These resources are useful throughout the week.

| Resource | Purpose |
|---|---|
| [HackerRank Python](https://www.hackerrank.com/domains/python) | Topic-wise coding problems |
| [Python Tutor](https://pythontutor.com/) | Visualize code execution |
| [Programiz Python](https://www.programiz.com/python-programming) | Quick explanations and examples |
| [Official Python Documentation](https://docs.python.org/3/tutorial/) | Reference material |

**Important:** CS50P is our primary learning resource. The remaining resources are supplementary. You do not need to complete every course or solve every problem on these platforms.

---

# Part 3 — Final Assignment

# Genetic Algorithm-Based Number Optimizer

## Problem Statement

You are required to implement a simple Genetic Algorithm (GA) in Python.

Your task is to evolve a population of candidate solutions to find the value of `x` that maximizes the following function:

\[
f(x)=-(x-7)^2+49
\]

The search space is:

\[
-32 \leq x \leq 31
\]

The optimal solution is:

\[
x=7,\qquad f(7)=49
\]

However, you are NOT allowed to simply calculate the maximum mathematically and print the answer.

You must implement an evolutionary algorithm that discovers the solution through successive generations.

## Algorithm Requirements

Your implementation must contain the following components.

### 1. Individual Representation

Each individual represents one candidate solution.

Represent its chromosome using a 6-bit binary string.

For example:

`001111`

The binary chromosome represents an integer between 0 and 63.

Decode it into the search space using:

\[
x = \text{binary\_value} - 32
\]

Each individual must have:
- A chromosome.
- A decoded value of `x`.
- A fitness value.

Implement an `Individual` class to represent candidates.

### 2. Population Initialization

Generate an initial population of randomly initialized individuals.

The population should contain a configurable number of individuals.

### 3. Fitness Evaluation

Calculate the fitness of every individual using:

\[
fitness(x)=-(x-7)^2+49
\]

Higher fitness indicates a better candidate.

### 4. Selection

Implement a selection mechanism to choose parents for reproduction.

Use tournament selection:

1. Randomly select a small group of individuals.
2. Compare their fitness values.
3. Select the individual with the highest fitness.
4. Repeat to obtain the required parents.

### 5. Crossover

Implement single-point crossover.

Given two parent chromosomes:

```text
Parent 1: 001101
Parent 2: 110010
```

Choose a random crossover position and exchange the corresponding chromosome sections to generate two offspring.

### 6. Mutation

Implement bit-flip mutation.

For every bit in an offspring chromosome:

- Generate a random probability.
- If it is below the mutation probability, flip the bit.
- Otherwise, leave it unchanged.

For example:

```text
Before: 001101
After:  011101
```

### 7. Generation Replacement

Create successive generations using selection, crossover and mutation.

Implement elitism: preserve the best individual from the current generation so that the best solution discovered so far is not lost.

Repeat this process for a configurable number of generations.

### 8. Performance Tracking

Track the following statistics for every generation:

- Best fitness.
- Average fitness.
- Best candidate value.

Display these statistics after every generation.

### 9. Saving Results

Save the best solution and generation statistics to a JSON file.

Your program should also be able to load previously saved results.

---

## Implementation Requirements

Your code must demonstrate the following Python concepts:

| Python concept | Where to use it |
|---|---|
| Variables and data types | Fitness, probabilities and parameters |
| Conditionals | Selection, mutation and termination |
| Loops | Population processing and generations |
| Lists | Chromosomes and populations |
| Dictionaries | Generation statistics |
| Functions | Fitness, selection, crossover and mutation |
| Classes | Individual and Genetic Algorithm |
| Modules | Separate code into multiple files |
| Random module | Initialization and evolution |
| File handling | Saving and loading results |
| Exception handling | Invalid configurations and file errors |

Use meaningful function names, appropriate variable names and comments where necessary.

## Suggested Project Structure

```text
genetic_optimizer/
│
├── main.py
├── individual.py
├── genetic_algorithm.py
├── fitness.py
├── config.py
│
├── results/
│   └── statistics.json
│
└── README.md
```

You are free to modify this structure as long as your implementation remains modular.

## Configurable Parameters

Your implementation should allow users to configure:

- Population size
- Number of generations
- Mutation probability
- Crossover probability
- Tournament size

Do not hardcode these values throughout your implementation.

## Expected Output

Your program should produce output resembling:

```text
Generation 1
Best Candidate: 12
Best Fitness: 24
Average Fitness: ...

Generation 2
Best Candidate: 9
Best Fitness: 45
Average Fitness: ...

...

Final Results
Best Candidate: 7
Best Fitness: 49
```

The exact progression will vary because the algorithm uses randomness.

The algorithm should reliably find the optimum across repeated runs with sensible configurations, but reaching it in a particular generation is not guaranteed.

## Submission Requirements

Submit:

1. Complete Python source code.
2. A README explaining your implementation.
3. A JSON file containing generation statistics.
4. A short explanation of how selection, crossover, mutation and elitism work in your implementation.

## Bonus Challenges

These are optional:

1. Implement roulette-wheel selection.
2. Experiment with different mutation probabilities.
3. Compare tournament selection and roulette-wheel selection.
4. Plot best and average fitness against generation number using Matplotlib.
5. Run the algorithm multiple times and compare convergence rates.

---

# Final Note

Do not copy an existing Genetic Algorithm implementation.

The objective is to understand the concepts and implement them independently.

You are allowed to refer to documentation and tutorials, but you should be able to explain every major component of your implementation.

**This assignment is our first step towards MarI/O.** In the coming weeks, we will replace simple candidate solutions with neural network genomes and evolve agents capable of playing Super Mario.
