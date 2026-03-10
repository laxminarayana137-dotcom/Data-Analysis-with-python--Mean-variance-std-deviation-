# Mean-Variance-Standard Deviation Calculator

This project is part of the **freeCodeCamp Data Analysis with Python certification**.
The goal of the project is to build a Python function that calculates statistical values from a **3×3 matrix using NumPy**.

## Project Description

The program defines a function called `calculate()` that takes a list containing **9 numbers**, converts it into a **3×3 NumPy matrix**, and calculates the following statistics:

* Mean
* Variance
* Standard Deviation
* Maximum
* Minimum
* Sum

These values are calculated for:

1. **Columns**
2. **Rows**
3. **Entire Matrix (flattened)**

The function returns the results in a structured **Python dictionary**.

## Technologies Used

* Python
* NumPy

## Project Structure

```
mean-variance-standard-deviation-calculator
│
├── mean_var_std.py      # Main function implementation
├── main.py              # File used to run and test the program
├── test_module.py       # Unit tests for validation
└── README.md            # Project documentation
```

## Function Implementation

The core function:

```python
def calculate(lst):
```

### Requirements

* Input list must contain **exactly 9 numbers**
* The list is reshaped into a **3×3 NumPy array**
* If the list length is not 9, the program raises:

```
ValueError: List must contain nine numbers.
```

## Example

### Input

```python
calculate([0,1,2,3,4,5,6,7,8])
```

### Output

```
{
 'mean': [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
 'variance': [[6.0, 6.0, 6.0], [0.6666666666666666, 0.6666666666666666, 0.6666666666666666], 6.666666666666667],
 'standard deviation': [[2.449489742783178, 2.449489742783178, 2.449489742783178], [0.816496580927726, 0.816496580927726, 0.816496580927726], 2.581988897471611],
 'max': [[6, 7, 8], [2, 5, 8], 8],
 'min': [[0, 1, 2], [0, 3, 6], 0],
 'sum': [[9, 12, 15], [3, 12, 21], 36]
}
```

## How to Run

1. Clone the repository

```
git clone https://github.com/yourusername/mean-variance-standard-deviation-calculator.git
```

2. Navigate to the project directory

```
cd mean-variance-standard-deviation-calculator
```

3. Run the program

```
python3 main.py
```

## Learning Outcome

This project helped reinforce:

* NumPy array manipulation
* Statistical operations using NumPy
* Python dictionary structuring
* Writing clean and testable functions

## Author

Created as part of the **freeCodeCamp Data Analysis with Python Certification**.
