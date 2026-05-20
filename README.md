# Loan Calculator (Java)

A Java console application that calculates:

- Monthly EMI (Equated Monthly Installment)
- Total payment over the full loan term
- Total interest paid

## Features

- EMI calculation using standard reducing-balance formula
- Total interest and total payment summary
- Basic input validation for invalid or negative values

## Formula Used

EMI is calculated as:

EMI=P× r(1+r)^n/(1+r)^n -1

Where:

- P = principal loan amount
- r = monthly interest rate (annual rate / 12 / 100)
- n = total number of monthly installments (years × 12)

## Requirements

- Java 8 or higher
- Command line terminal (PowerShell, CMD, or bash)

## Project Structure

src/
LoanCalculator.java

## Compile

javac src/LoanCalculator.java

## Run

java -cp src LoanCalculator

## Validation Rules

- Principal must be greater than 0
- Interest rate cannot be negative
- Tenure must be greater than 0