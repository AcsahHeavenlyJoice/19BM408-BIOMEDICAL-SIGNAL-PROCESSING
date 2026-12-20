# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (8)" src="https://github.com/user-attachments/assets/644198d7-759e-4243-b8d0-2ae0d6858572" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (9)" src="https://github.com/user-attachments/assets/91427071-9a67-4647-b189-29bb55e2c740" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (7)" src="https://github.com/user-attachments/assets/500dc0b8-c985-4044-94cb-29a824df6262" />

# RESULT :
The FIR filter was designed using Rectangular window.
