# Free-Space Optical Communication (FSO) Implementation

## Aim: 
To implement and analyze a free space optical communication link using a laser/LED transmitter and photodiode/APD receiver.

## Apparatus/Software Required:
Python Colab

## Theory:
	FSO uses light beams to transmit data through free space instead of fiber.
	Performance depends on distance, alignment, and atmospheric attenuation.
	Received power decreases exponentially with distance.

## Formula:
Loss=10⋅〖log⁡〗_10 (P_in/P_out )

## 1
## Setup the Transmitter
Info
Prepare the optical source for transmission.
	Use a Laser/LED source
	Mount it on an optical bench
	Ensure stable power supply

## 2
## Align the Optical Path
Warning
Proper alignment ensures maximum received signal.
	Place transmitter and receiver in line of sight
	Adjust using lenses/mirrors if needed
	Minimize beam divergence

## 3
## Connect the Receiver
Setup the photodiode/APD to detect the optical signal.
	Mount detector opposite to transmitter
	Connect to oscilloscope for signal observation
	Record received power

## 4
## Measure Received Power
Collect data at different distances.
Loss = 10 log10(Pin / Pout)
	Vary distance (1 m, 5 m, 10 m, etc.)
	Note received power in µW
	Calculate link loss

## 5
## Plot Graphs
Visualize performance of FSO link.
	Plot Received Power vs Distance
	Observe exponential decay trend
	Compare with theoretical model

## 6
## Conclude Results
Success
Summarize findings of the experiment.
	Reliable communication up to ~10 m indoors
	Loss increases with distance
	Alignment critical for performance

## Python Code
```PY
import numpy as np
import matplotlib.pyplot as plt

lambda_nm, lambda0, L = 1550, 550, 2
V_range = np.linspace(0.1, 20, 100)
R_range = np.linspace(0, 50, 100)

def kruse_q(V):
    return 1.6 if V > 50 else 1.3 if V > 6 else 0.585 * V**(1/3) + 0.34

q = np.array([kruse_q(v) for v in V_range])
alpha = (3.91 / V_range) * (lambda_nm / lambda0)**(-q)
tau = 4.343 * alpha * L

A_rain = 1.076 * R_range**0.67

# 1. Visibility vs Attenuation
plt.figure()
plt.plot(V_range, tau)
plt.xlabel("Visibility (km)")
plt.ylabel("Atmospheric Attenuation (dB)")
plt.title("FSO Attenuation vs Visibility (Kruze Model)")
plt.grid()
plt.show()

# 2. Rain Attenuation
plt.figure()
plt.plot(R_range, A_rain)
plt.xlabel("Rain Rate (mm/hr)")
plt.ylabel("Rain Attenuation (dB/km)")
plt.title("Rain Attenuation in FSO Link")
plt.grid()
plt.show()

# 3. Wavelength Impact
lambda_range = np.linspace(800, 1600, 100)
tau_lambda = [
    4.343 * (3.91 / 2) * (lam / lambda0)**(-kruse_q(2)) * L
    for lam in lambda_range
]

plt.figure()
plt.plot(lambda_range, tau_lambda)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Attenuation (dB)")
plt.title("Attenuation vs Wavelength (Fog Condition)")
plt.grid()
plt.show()
```
## Output
 
<img width="573" height="918" alt="image" src="https://github.com/user-attachments/assets/21a038f8-6b79-4bec-8264-46b2785260f1" />

<img width="572" height="457" alt="image" src="https://github.com/user-attachments/assets/74adf65d-70f9-45a5-828d-7e0359ab0533" />

## Result

Reliable FSO link up to ~10 m indoors; beyond that, signal quality degrades significantly. 
