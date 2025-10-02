# Maior Subsequência Crescente (MSC) / Longest Increasing Subsequence (LIS)

Implementation of algorithms to solve two related problems in sequence analysis:

1. **Maior Subsequência Crescente (MSC)**  
   Given a sequence of integers `x = x0, x1, …, xk`, compute:  
   - The length of the longest strictly increasing subsequence of `x`.  
   - The number of distinct subsequences of maximum length.  

   Example:  
   Input: 12637  
   Output: 4 2   (two LIS subsequences of length 4: 1-2-6-7 and 1-2-3-7)

2. **Maior Subsequência Comum Crescente (MSCC)**  
   Given two sequences `x` and `y`, compute:  
   - The length of the longest strictly increasing subsequence common to both.  
   - The number of distinct subsequences of maximum length.  

   Example:  
   Input:  
   12637  
   12473  

   Output: 3 2   (two common LIS subsequences of length 3: 1-2-3 and 1-2-7)

---

## Project Structure
- `MSC.c` → Source code in C  
- `relatorio.pdf` → Project report (in Portuguese)  
- `enunciado.pdf` → Original assignment statement (in Portuguese)  

---

## How to Compile & Run
Compile with GCC (C):  
```bash
gcc -O3 -Wall -ansi msc.c -o msc -lm
```

Run with input from file or standard input:  
```bash
./msc < input.txt
```

**Input format:**  
1. First line contains an integer (problem number):  
   - `1` → Problem 1 (MSC on one sequence)  
   - `2` → Problem 2 (MSCC on two sequences)  
2. Following lines contain the integer sequences.  

**Output:**  
- Two integers separated by a space:  
  - `t` = length of the longest subsequence  
  - `c` = number of maximum-length subsequences  

---

## Example

Input:  
```
1
12637
```
Output:  
```
4 2
```

Input:  
```
2
12637
12473
```
Output:  
```
3 2
```

---

## Notes
- Developed in C as part of a university project (Análise e Síntese de Algoritmos).  
- Evaluated in an automated system (Mooshak) with multiple hidden test cases.  
- Implementation prioritizes efficiency (`O(n log n)` approaches).  
