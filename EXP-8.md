# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (12)" src="https://github.com/user-attachments/assets/2f522019-e023-47f7-9408-c8140ea83c19" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (13)" src="https://github.com/user-attachments/assets/f8192151-9901-484e-9b74-2a1028659220" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (14)" src="https://github.com/user-attachments/assets/55bd907e-e295-41f5-914e-773adceda6a0" />

# OUTPUT GRAPH :

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (10)" src="https://github.com/user-attachments/assets/edf09bfb-87ec-44b1-a9c6-2921ee178bdf" />

<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (11)" src="https://github.com/user-attachments/assets/f4c1c7d5-40ae-489e-bae0-6b29a214ee1d" />

# RESULT :
The FIR filter was designed using Hamming window .

