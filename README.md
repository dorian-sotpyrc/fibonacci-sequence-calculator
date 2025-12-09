# Build A Fibonacci Sequence Calculator in Python
A simple calculator to generate Fibonacci sequences in Python.

## Overview
This repository provides a simple calculator to generate Fibonacci sequences in Python. It is designed for developers looking to understand the Fibonacci sequence generation and its implementation in a straightforward manner. This project is part of the PLEX ecosystem, with further details available in the related article and tool.

## Features
- Generates Fibonacci sequences up to a specified number.
- Simple and clear implementation.
- Well-documented code for easy understanding.

## Project Structure
```
fibonacci-sequence-calculator/
├── fibonacci.py           # Core module for Fibonacci sequence generation
├── examples/
│   └── demo.py           # Example usage of the Fibonacci calculator
├── tests/
│   └── test_fibonacci.py  # Placeholder for unit tests
└── README.md
```

## How it works
The core functionality is encapsulated in the `fibonacci.py` module, which provides a function to generate Fibonacci numbers. The flow is straightforward: the user calls the function with a limit, and it returns the Fibonacci sequence up to that limit.

## Installation
```bash
git clone git@github-dorian:dorian-sotpyrc/fibonacci-sequence-calculator.git
cd fibonacci-sequence-calculator
```

## Usage
- CLI usage:
    ```bash
    python3 examples/demo.py
    ```
- Python import usage:
    ```python
    from fibonacci import generate_fibonacci
    print(generate_fibonacci(10))  # Outputs Fibonacci sequence up to 10
    ```

## Tests
To run tests, execute:
```bash
python -m pytest
```

## PLEX article & Medium
This repo is explained in more detail in the PLEX article:
https://plexdata.online/post/build-a-fibonacci-sequence-calculator-in-python

You can also follow Dorian’s broader writing on Medium:
https://medium.com/@doriansotpyrc

## PLEX tool
There is also a PLEX browser tool version of this project available at /tools/fibonacci-calculator-tool.

## Roadmap / Extensions
- Add more advanced features like memoization.
- Implement a GUI for the calculator.
- Create a web version of the Fibonacci calculator.

## SEO Keywords
Fibonacci, Python, calculator, sequence, programming, tutorial, PLEX

## License
MIT