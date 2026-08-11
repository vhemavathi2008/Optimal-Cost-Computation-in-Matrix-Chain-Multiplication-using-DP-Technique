Here’s a clean **GitHub README.md** for your project:

````markdown
# Matrix Chain Multiplication using Dynamic Programming

## 📌 Project Overview

This project implements the **Matrix Chain Multiplication (MCM)** problem using the **Dynamic Programming** technique.

The application calculates the minimum number of scalar multiplications required to multiply a chain of matrices and displays the optimal parenthesization.

It also generates the complete **DP Cost Table** for understanding how the optimal solution is calculated.

---

## 🎯 Objective

The main objective is to determine the most efficient order of multiplying a sequence of matrices.

Matrix multiplication is associative, which means the order of multiplication can be changed without changing the final result. However, different orders can require significantly different numbers of scalar multiplications.

This project finds the order with the **minimum computational cost**.

---

## ⚙️ Features

- Enter custom matrix dimensions
- Calculate minimum scalar multiplication cost
- Display optimal parenthesization
- Generate the Dynamic Programming cost table
- Simple and responsive user interface
- Runs directly in a web browser
- No external libraries required

---

## 🧮 Example

### Input

```text
10, 30, 5, 60, 10
````

This represents the following matrices:

```text
A1 = 10 × 30
A2 = 30 × 5
A3 = 5 × 60
A4 = 60 × 10
```

### Output

```text
Minimum Scalar Multiplications:
4500
```

```text
Optimal Parenthesization:
((A1 × A2) × (A3 × A4))
```

---

## 🧠 Dynamic Programming Approach

Let:

```text
m[i][j]
```

represent the minimum number of scalar multiplications required to multiply matrices from `Ai` to `Aj`.

The recurrence relation is:

```text
m[i][j] =
min {
    m[i][k]
    + m[k+1][j]
    + p[i-1] × p[k] × p[j]
}
```

where `k` represents the possible position at which the matrix chain can be divided.

The algorithm considers all possible divisions and stores the minimum cost for each subproblem.

---

## 📊 DP Table

The application displays a DP cost table where:

* `m[i][j]` represents the minimum multiplication cost.
* Values below the main diagonal are not required.
* The final answer is stored in `m[1][n]`.

---

## 💻 Technologies Used

* HTML5
* CSS3
* JavaScript
* Dynamic Programming

---

## 📁 Project Structure

```text
Matrix-Chain-Multiplication/
│
├── index.html
└── README.md
```

All HTML, CSS, and JavaScript code is contained in a single `index.html` file.

---

## 🚀 How It Works

1. Enter the matrix dimensions separated by commas.
2. Click the **Calculate** button.
3. The application creates the matrices.
4. Dynamic Programming calculates the minimum multiplication cost.
5. The optimal parenthesization is generated.
6. The DP cost table is displayed.

---

## ⏱️ Complexity

### Time Complexity

```text
O(n³)
```

### Space Complexity

```text
O(n²)
```

---

## 🌐 Application

This project can be hosted using **GitHub Pages** and accessed directly through a web browser.
---

## ⭐ Conclusion

Matrix Chain Multiplication is a classic Dynamic Programming problem that demonstrates how overlapping subproblems and optimal substructure can be used to efficiently solve an optimization problem.

This project provides an interactive way to understand the algorithm and visualize its DP cost table.

```
```
