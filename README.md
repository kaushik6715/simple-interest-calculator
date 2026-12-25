# Simple Interest Calculator

## Project Description
The Simple Interest Calculator is a simple application designed to calculate the interest earned or paid on a principal amount over a specific period at a given rate of interest.

## Formula

**Simple Interest = (P × R × T) / 100**

Where:
- P = Principal Amount
- R = Annual Rate of Interest
- T = Time Period (in years)

## Example

**Input:**
- Principal Amount = ₹10,000
- Rate of Interest = 5%
- Time Period = 2 years

**Calculation:**

SI = (10000 × 5 × 2) / 100

**Output:**
- Simple Interest = ₹1,000
- Total Amount = ₹11,000

## Features
- Accepts principal amount.
- Accepts rate of interest.
- Accepts time period.
- Calculates simple interest.
- Displays the total amount.

## Technologies Used
- Programming Language: Python

## Python Code

```python
principal = float(input("Enter principal amount: "))
rate = float(input("Enter rate of interest: "))
time = float(input("Enter time in years: "))

simple_interest = (principal * rate * time) / 100
total_amount = principal + simple_interest

print("Simple Interest:", simple_interest)
print("Total Amount:", total_amount)
```

## Author
Kaushik

## License
This project is open-source and available for educational purposes.
