# Smart-Signal-Analyzer-using-Python
A Python-based signal analyzer that generates signals and visualizes their frequency spectrum using FFT.
from signal_generator import generate_signal
from fft_analysis import compute_fft
import matplotlib.pyplot as plt

signal, t = generate_signal('sine', freq=5, noise=True)

freq, magnitude = compute_fft(signal, t)

plt.figure()

plt.subplot(2,1,1)
plt.plot(t, signal)
plt.title("Time Domain Signal")

plt.subplot(2,1,2)
plt.plot(freq, magnitude)
plt.title("Frequency Domain (FFT)")

plt.tight_layout()
plt.show()
import numpy as np

def generate_signal(signal_type, freq=5, duration=1, fs=500, noise=False):
    t = np.linspace(0, duration, fs)

    if signal_type == 'sine':
        signal = np.sin(2 * np.pi * freq * t)
    elif signal_type == 'square':
        signal = np.sign(np.sin(2 * np.pi * freq * t))
    else:
        signal = np.abs(np.sin(2 * np.pi * freq * t))

    if noise:
        signal += np.random.normal(0, 0.5, len(signal))

    return signal, t