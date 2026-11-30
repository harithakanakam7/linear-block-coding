## Aim
To implement Linear Block Coding using Python and perform codeword generation, Hamming weight calculation, minimum Hamming distance calculation, and single-bit error detection and correction using the Syndrome method.

## Description
This program implements Linear Block Coding for digital communication. It accepts a parity matrix as input and generates the Generator Matrix (G) and Parity Check Matrix (H).

All possible message combinations are generated and encoded into codewords. The Hamming weight of each codeword and the minimum Hamming distance are calculated.

The program also accepts a received codeword, calculates its syndrome, identifies a single-bit error, generates the error vector, and corrects the received codeword.

## Concepts Used
- Linear Block Coding
- Generator Matrix (G)
- Parity Matrix (P)
- Parity Check Matrix (H)
- Hamming Weight
- Minimum Hamming Distance
- Syndrome Calculation
- Error Detection and Correction

## Formulae

**Generator Matrix:**

G = [P | I_k]

**Parity Check Matrix:**

H = [I_(n-k) | P^T]

**Codeword Generation:**

C = M × G mod 2

**Syndrome Calculation:**

S = r × H^T mod 2

## Requirements
- Python 3.x
- NumPy

Install NumPy:

```bash
pip install numpy
```

## Execution
Run the program:

```bash
python linear_block_code.py
```

Enter the number of parity bits, message bits, and the parity matrix row by row. The program generates all possible messages and codewords, calculates the Hamming weights and minimum Hamming distance, and displays the Parity Check Matrix.

Finally, enter the received codeword to calculate the syndrome, identify the error, and display the corrected codeword.


## code
```import numpy as np

pb = []
col = int(input("Enter the Parity bits : "))      # n-k
row = int(input("Enter the Message bits : "))     # k

# -----------------------------
# Construct Parity Matrix P
# -----------------------------
for i in range(row):
    p = list(map(int, input(f"Enter row {i+1} (space separated) : ").split()))
    pb.append(p)

P = np.array(pb, dtype=int)

# -----------------------------
# Generator Matrix G = [P | I]
# -----------------------------
I_k = np.eye(row, dtype=int)
G = np.hstack((P, I_k))

print("\nGenerator Matrix (G):")
for r in G:
    print(" ".join(map(str, r)))

# Code parameters
k = row
n = G.shape[1]

# -----------------------------
# Generate all possible messages
# -----------------------------
messages = np.array([[int(x) for x in format(i, f'0{k}b')] for i in range(2**k)])

# Generate codewords
codewords = np.mod(np.dot(messages, G), 2)

print("\nMessage   Codeword   Weight")
weights = []

for i in range(len(messages)):
    wt = np.sum(codewords[i])
    weights.append(wt)
    print(" ".join(map(str, messages[i])), "   ",
          " ".join(map(str, codewords[i])), "   ", wt)

# Minimum Hamming distance
d_min = np.min([w for w in weights if w != 0])
print("\nMinimum Hamming Distance:", d_min)

# -----------------------------
# Parity Check Matrix H = [I | P^T]
# -----------------------------
I_r = np.eye(col, dtype=int)
H = np.hstack((I_r, P.T))

print("\nParity Check Matrix (H):")
for r in H:
    print(" ".join(map(str, r)))

H_T = H.T

# -----------------------------
# Receive Codeword
# -----------------------------
rc = list(map(int, input("\nEnter the received codeword : ").split()))
r = np.array(rc)

# Syndrome
S = np.mod(np.dot(r, H_T), 2)

print("Syndrome :", " ".join(map(str, S)))

# -----------------------------
# Error Detection & Correction
# -----------------------------
error = np.zeros(n, dtype=int)

for i in range(n):
    if np.array_equal(H_T[i], S):
        error[i] = 1
        break

print("Error Vector :", " ".join(map(str, error)))

# Corrected codeword
corrected = np.mod(r + error, 2)
print("Corrected Codeword :", " ".join(map(str, corrected)))

```
## Output
<img width="690" height="670" alt="image" src="https://github.com/user-attachments/assets/8095ba2d-bcef-4559-b7bc-70687fb794cc" />

<img width="743" height="267" alt="image" src="https://github.com/user-attachments/assets/ae7a5b26-66b6-430c-a3b2-4263c1c3dd4a" />



## Error Correction Capability
The minimum Hamming distance determines the error detection and correction capability.

- Error detection capability = d_min - 1
- Error correction capability = floor((d_min - 1)/2)

For a minimum Hamming distance of 3:
- Detects up to 2 bit errors
- Corrects up to 1 bit error

## Result
Linear Block Coding was implemented successfully using Python. The program generates codewords, calculates the minimum Hamming distance, and performs single-bit error detection and correction using syndrome calculation.
