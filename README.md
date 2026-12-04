# Room-acoustics-RT60-analyzer
Multi band python acoustics analyzer, measuring RT60 via Schroeder integration and Sabine prediction
 Python engineering tool that measures room Reverberation Time ($RT_{60}$) across standard ISO 3382 octave bands (125 Hz – 4000 Hz) using **Schroeder Backward Integration**, and compares measured acoustic decay against **Sabine theoretical predictions**.

## Key Features
* **ISO Octave-Band Filtering:** Applies 4th-order Butterworth bandpass filters across 125 Hz, 250 Hz, 500 Hz, 1 kHz, 2 kHz, and 4 kHz.
* **Schroeder Energy Decay & $T_{20}$ Regression:** Calculates logarithmic decay curves and extracts $RT_{60}$ via linear regression between -5 dB and -25 dB.
* **Sabine Theoretical Modelling:** Computes expected $RT_{60} = \frac{0.161V}{A}$ from room geometry and frequency-dependent surface absorption coefficients.
* **Synthetic Unit Testing:** Includes a synthetic impulse response generator (`generate_test_wav.py`) to validate DSP accuracy under controlled Signal-to-Noise Ratios.

## Sample Output
![RT60 Comparison Chart](rt60_comparison_chart.png)

## Built With
* Python 3, `NumPy`, `SciPy`, `Matplotlib`
* Developed and verified in Google Collab
