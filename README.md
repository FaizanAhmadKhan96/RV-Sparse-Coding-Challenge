# RV-Sparse Coding Challenge

This repository contains my solution to the RV-Sparse coding challenge.  
The task focuses on implementing sparse matrix-vector multiplication (SpMV) using the Compressed Sparse Row (CSR) format in C, with the constraint that **no dynamic memory allocation is performed inside the core function**.

---

## Problem Overview

Given a dense matrix `A` (stored in row-major order) and a vector `x`, the goal is to:

1. Scan the matrix `A` and identify all non-zero elements  
2. Store these elements in CSR format using pre-allocated buffers  
3. Compute the matrix-vector product `y = A * x` using the CSR representation  
4. Write the result into a caller-provided output array  

---

## Approach

The solution is structured into two main phases:

### 1. CSR Conversion
The dense matrix is traversed row by row.  
For each non-zero element:
- Its value is stored in the `values` array  
- Its column index is stored in `col_indices`  
- Row boundaries are tracked using `row_ptrs`  

This effectively converts the dense matrix into CSR format without allocating any additional memory.

### 2. Sparse Matrix-Vector Multiplication
Using the CSR representation:
- Each row is processed independently  
- Only non-zero elements are used in the computation  
- The result is accumulated into the output vector `y`  

This avoids unnecessary multiplications with zero values and improves efficiency.

---

## Build and Run

You can compile and run the program using:

```bash
gcc -o run challenge.c -lm
./run
```

---

## Result

The implementation was tested using a built-in test harness that generates random matrices with varying sizes and sparsity levels.

All test cases pass successfully, as shown below:
<img width="838" height="942" alt="image" src="https://github.com/user-attachments/assets/b36be92c-5f52-4902-bba3-22cfc3c641f5" />
