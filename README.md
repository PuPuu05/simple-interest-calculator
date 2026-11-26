# Simple Interest Calculator

A simple program that calculates simple interest.

## Formula

Simple Interest = (P × R × T) / 100

- P: principal amount
- R: annual interest rate (%)
- T: time in years

## Example

P = 1000, R = 5, T = 2 → Simple Interest = (1000 × 5 × 2) / 100 = 100

## Code (Python)

```python
p = float(input("Principal: "))
r = float(input("Rate (%): "))
t = float(input("Time (years): "))
print("Simple Interest =", p * r * t / 100)
```

## Usage

Run the script and enter the principal, rate and time.
