# Piano Synthesis & Noise Cancellation

A Python signal-processing project in two parts: first a short piano piece is synthesised from pure sine tones, then random noise is added to it and removed again by analysing the signal in the frequency domain.

> Built for the Signals and Systems course at the German University in Cairo.
> Team: [add teammate's name, or remove this line if it was solo work]

## Part 1: Synthesising a song (`Milestone1.py`)

- The song lasts 6 seconds and is made of 8 notes.
- Each note plays two frequencies at once, like a pianist's two hands: a left-hand note from the 3rd octave and a right-hand note an octave higher in the 4th octave.
- Every tone is a sine wave `sin(2πft)` switched on only during its interval `[tᵢ, tᵢ + Tᵢ]`. All tones are summed into one signal `x(t)`.
- The script plots the waveform and plays the song.

## Part 2: Noise cancellation (`Milestone2.py`)

1. **Add noise**: two random frequencies `fn1` and `fn2` are picked and added to the song as `n(t) = sin(2πfn1·t) + sin(2πfn2·t)`. It sounds like someone pressing two piano keys non-stop.
2. **Go to the frequency domain**: the noisy song is transformed with the FFT.
3. **Find the noise**: the two noise tones show up as peaks taller than anything in the original song, so they are located by thresholding the spectrum.
4. **Remove it**: the two detected sine waves are subtracted from the noisy signal, and the cleaned song is played back.
5. **Plot**: the original, noisy and filtered signals are shown in both the time domain and the frequency domain.

## Running it

```bash
pip install numpy scipy matplotlib sounddevice
python Milestone1.py   # synthesise and play the song
python Milestone2.py   # add noise, remove it, plot and play the result
```

## Tech

Python · NumPy · SciPy (FFT) · Matplotlib · sounddevice
