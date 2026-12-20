# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (4)" src="https://github.com/user-attachments/assets/b28b11a4-0e30-4869-ae4c-4fce0d948489" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (5)" src="https://github.com/user-attachments/assets/c5176199-1cde-4252-b72f-51774e647e1e" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (3)" src="https://github.com/user-attachments/assets/b7617489-e3dd-4521-9c7e-373139f22742" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 20 AM (6)" src="https://github.com/user-attachments/assets/427d8a74-2e88-4aea-b569-203d51766f9d" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



