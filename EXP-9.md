# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (16)" src="https://github.com/user-attachments/assets/c46f7ee7-a72c-49e3-af5a-8472f91507e6" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (17)" src="https://github.com/user-attachments/assets/d4ab681d-59a0-4ed8-88e2-33fc3110f1cc" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (15)" src="https://github.com/user-attachments/assets/a4c1fedc-a766-43c9-b36f-9a4df96ab128" />

# RESULT :
The FIR filter was designed using Hanning window.
