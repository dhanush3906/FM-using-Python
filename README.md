## Aim

To implement and analyze frequency modulation (FM) using Python's NumPy and Matplotlib libraries.

## Apparatus Required

Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer
Theory

Frequency Modulation (FM) is a method of transmitting information over a carrier wave by varying its frequency in accordance with the amplitude of the input signal (message signal). The frequency of the carrier wave is varied according to the instantaneous amplitude of the message signal. The general form of an FM signal is:

## Algorithm

Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
Generate Time Axis: Create a time vector for the signal duration.
Generate Message Signal: Define the message signal as a cosine wave.
Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
Generate FM Signal: Apply the FM modulation formula to obtain the modulated signal.
Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.
## Program
```

import numpy as np
import matplotlib.pyplot as plt

Am = 5.2
Ac = 10.4
fm = 467
fc = 4670
fs = 46700
b = 5.3

t = np.arange(0, 2/fm, 1/fs)

m = Am * np.cos(2 * np.pi * fm * t)
plt.subplot(3, 1, 1)
plt.plot(t, m)
plt.title("Message Signal (m)")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

c = Ac * np.cos(2 * np.pi * fc * t)
plt.subplot(3, 1, 2)
plt.plot(t, c)
plt.title("Carrier Signal (c)")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

s = Ac * np.cos((2 * np.pi * fc * t) + b * np.sin(2 * np.pi * fm * t))
plt.subplot(3, 1, 3)
plt.plot(t, s)
plt.title("Frequency Modulated Signal (s)")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

plt.tight_layout()
plt.show()
```
## Output Waveform
<img width="779" height="595" alt="image" src="https://github.com/user-attachments/assets/bdf21125-f7b7-44bb-be70-d74c82efc671" />



## Tabular Column
![WhatsApp Image 2025-12-03 at 13 11 26_d64adefe](https://github.com/user-attachments/assets/302f2216-eb5a-4985-8878-2d0a7aea0353)


Result

The message signal, carrier signal, and frequency modulated (FM) signal will be displayed in separate plots. The modulated signal will show frequency variations corresponding to the amplitude of the message signal.
