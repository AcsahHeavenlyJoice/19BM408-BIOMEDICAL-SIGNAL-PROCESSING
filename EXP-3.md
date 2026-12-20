# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (7)" src="https://github.com/user-attachments/assets/37952248-4152-449d-b5b5-955812ee77e9" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (8)" src="https://github.com/user-attachments/assets/6c8d9d58-032f-4e17-a52f-bf2423272546" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (9)" src="https://github.com/user-attachments/assets/67923a82-8a1f-4843-b9ba-d5ad248c79d5" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (10)" src="https://github.com/user-attachments/assets/ccd1987d-acba-4f13-8f5f-e0be92df3bd3" />

# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


