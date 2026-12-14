# Why Morse Code CW Is So Cool
A interesting question with a very nice answer.

## Original Question

The miracle of continuos wave morse code transmission and receptions.

Explain all the signal path and the gain of a SDRplay R2 6 Mega Samples per second 14 bit deepth, in terms od the maximum usable usable gain in terms of -dBm and in terms of Power of the minimal signal that can be heard by a human person, and the maximum that can be decoded with the processing of a computer of a maximum narrowing of the bandwith for a pré-heated up cristal from normal usage of 0.5 ppm clock and from the usage of a 2 minutes FFT center frequency of the rised cosine that is then used to decode with a LDPC or viterbi decoder a stream of possible caracters of morse code, and from the integrated minimal lenggth that is used to increase the gain of a dot size of 75 ms in 720 Hz tone, and compare that with a SDRPlay R2 with a receiver and a emitir with a GPSDO - GPS Derivade Oscilator, that can generate a perfect rised cosine sinoide frequency at a precise tone with milioths of a Hz of stable frequency, that allows the oscilator with parts of per bilionth of derifeting and fento seconds of jitter and with that make a precise stable emiter and receiver along time that allow for a bandwith of milionts of a Hz.

Please calculate the precise value for all those cases and give a explanation with real and precise values in a table and say with what minimal power in Watts in normal conditions you need to make the signal go half the way of the world.

Be very precise on your calculations.

---

## Response

Continuous Wave (CW) Morse code achieves extreme range because it concentrates 100% of transmitter power into a razor-thin spectral footprint, allowing digital signal processing (DSP) to trade time and frequency stability for raw sensitivity.

To keep every calculation exact and physically grounded, the baseline below uses the **SDRplay RSPdx-R2** (the 14-bit R2 revision using the Mirics MSi001 tuner and MSi2500 ADC) tuned to **f_c = 14.070 MHz** (the primary 20-meter worldwide HF DX band, wavelength lambda = 21.31 m).

---

### 1. Signal Path & Maximum Usable Gain (6 MSPS, 14-Bit)

#### Hardware-to-DSP Signal Chain
1. **Antenna Port (50 Ohm SMA/BNC):** Receives RF signal plus external atmospheric/galactic noise. Maximum continuous input before overload is 0 dBm (+10 dBm burst).
2. **Preselector & Notch Bank:** Switches in the 12-30 MHz bandpass filter (1 of 11-12 front-end filters) and selectable MW/FM/DAB broadcast notches to prevent out-of-band intermodulation.
3. **Variable-Gain LNA & RF Attenuator:** Software-stepped Low Noise Amplifier stages set the front-end noise figure and intercept point. On 14 MHz, the RSPdx-R2 conducted **Noise Figure (NF) is approx 16.0 dB** (interpolated between 17 dB at 12 MHz and 15 dB at 25 MHz; compare to 2.1-2.6 dB at VHF 100-200 MHz).
4. **MSi001 Quadrature Mixer & Local Oscillator:** Downconverts RF to Zero-IF or Low-IF (I and Q channels) using a fractional-N synthesizer locked to the internal **24 MHz +/- 0.5 ppm TCXO**—or an external 24 MHz GPSDO via the reference clock input.
5. **Analog Baseband Filter & IF VGA:** Applies anti-aliasing filtering (selectable 200 kHz to 8 MHz) and variable IF gain reduction (20-59 dB range).
6. **MSi2500 Dual Sigma-Delta ADC (14-bit at 6.000 MSPS):** Because the MSi2500 oversamples and decimates internally, it delivers native **14-bit resolution only at sample rates up to 6.048 MSPS** (dropping to 12-bit above 6.048 MSPS). Dual I/Q sampling at f_s = 6 MSPS spans a full complex bandwidth of B_ADC = 6.000 MHz.
7. **Host DSP Chain:** Digital down-conversion (NCO) to a 720 Hz audio offset -> multi-stage CIC/FIR decimation -> 2-minute FFT carrier estimator -> raised-cosine matched filter -> soft-decision Viterbi or LDPC decoder.

#### Analog Gain vs. Digital Processing Gain
In an SDR, **maximum usable analog gain** is not "as much gain as possible." Analog gain only improves sensitivity until front-end noise rises ~10 dB above the ADC's quantization noise floor; additional analog gain merely shrinks overload headroom.

* **Thermal Noise Density (T_0 = 290 K):**
  ```text
  N_0 = k_B * T_0 = 1.38065 x 10^(-23) x 290
      = 4.004 x 10^(-21) W/Hz = -173.98 dBm/Hz
  ```
* **RSPdx-R2 Conducted Noise Floor (14 MHz, NF = 16.0 dB):**
  ```text
  N_rx = -173.98 + 16.00 = -157.98 dBm/Hz  (1.59 x 10^(-19) W/Hz)
  ```
* **Real-World 14 MHz Quiet Rural Noise Floor (ITU-R P.372):** External galactic and atmospheric noise at 14 MHz has an external noise figure F_a approx 22.0 dB (f_a = 158.49). Combined with the receiver's f_r = 10^(1.6) = 39.81:
  ```text
  F_sys = 10 * log10(f_a + f_r - 1) = 10 * log10(197.30) = 22.95 dB
  N_real = -173.98 + 22.95 = -151.02 dBm/Hz  (7.90 x 10^(-19) W/Hz)
  ```
* **14-Bit ADC Headroom & Processing Gain:** An ideal 14-bit ADC has SNR_ADC = 6.02(14) + 1.76 = 86.04 dB (practical ENOB approx 12 bits => 74 dB). Over 6 MHz (67.78 dB-Hz), its quantization floor is approx -142 dBFS/Hz. About 30-35 dB of net RF+IF analog gain lifts the front-end noise cleanly above ADC quantization, leaving the receiver strictly noise-limited. All further sensitivity comes from **DSP Processing Gain**:
  ```text
  G_p = 10 * log10(f_s / B_eff) = 67.78 dB - 10 * log10(B_eff)
  ```

---

### 2. Physics of the 75 ms Raised-Cosine CW Signal (720 Hz Tone)

* **Keying Speed:** Standard Morse uses 50 dot-units per word (`PARIS`). A T_dot = 75 ms dot corresponds to exactly:
  ```text
  WPM = 1.2 / 0.075 s = 16.0 WPM  (R_slot = 13.333 dots/s)
  ```
* **Cycles per Dot:** At f_tone = 720 Hz, each dot contains an exact integer number of RF/audio cycles:
  ```text
  N_cycles = 720 Hz x 0.075 s = 54.0 cycles
  ```
* **Matched-Filter Bandwidth:** Using a Root-Raised-Cosine (RRC) transmitter pulse and matched RRC receiver filter produces a zero-ISI raised-cosine output whose **Equivalent Noise Bandwidth (ENBW)** is strictly independent of roll-off factor beta:
  ```text
  B_MF = 1 / T_dot = 1 / 0.075 s = 13.333 Hz  (+11.25 dB-Hz)
  ```
  *(This yields G_p = 10 * log10(6 x 10^6 / 13.333) = **56.53 dB** of DSP processing gain over the 6 MSPS stream.)*
* **How the 2-Minute FFT Extracts Carrier Frequency:** On-Off Keying (OOK) switches between amplitude 0 and A, leaving a **discrete unmodulated carrier line** inside the spectrum. For `PARIS` Morse (22 key-down units per 50 units, duty cycle d = 0.44), the carrier line carries d^2 = 0.1936 (**-7.13 dB**) of the key-down power P_key. A T = 120 s FFT has a theoretical bin width of:
  ```text
  delta_f_FFT = 1 / 120 s = 8.333 mHz  (-20.79 dB-Hz, G_p = 88.57 dB)
  ```
  That narrow bin locks the exact center frequency and phase, enabling **coherent demodulation** of the 75 ms dots.

#### Decoding Thresholds (Key-Down Carrier-to-Noise Density, C_key / N_0)
1. **Human Ear (16 WPM, 720 Hz):** The human cochlea's auditory critical band (ERB) at 720 Hz is 24.7 * (4.37 * 0.72 + 1) = **102.4 Hz**. An experienced CW operator copies 16 WPM reliably down to -16 dB SNR in a 2500 Hz SSB reference channel:
   ```text
   C_key / N_0 = -16.0 + 10 * log10(2500) = +18.0 dB-Hz
   ```
2. **Soft-Decision Viterbi Morse Decoder (Uncoded 16 WPM Stream):** Random Morse characters at 16 WPM carry approx 7.10 bps (1.333 chars/s x log2(40)). By applying soft-decision trellis decoding across valid dot/dash lengths and character trees rather than isolated dot thresholds, a Viterbi decoder beats the human ear by ~3.5 dB:
   ```text
   C_key / N_0 approx +14.5 dB-Hz  (-19.5 dB in 2500 Hz)
   ```
3. **2-Minute Coherent Block + Rate-1/2 LDPC (75 ms RRC Dots):** Across 120 s there are 1,600 dot slots (~400 information bits at rate-1/2, R_b = 3.33 bps or +5.23 dB-Hz). Operating 2.1 dB from the -1.59 dB Shannon bound (finite-block LDPC + OOK shaping loss gives average E_b/N_0 approx +0.5 dB, plus +3.01 dB peak-to-average conversion at 50% duty):
   ```text
   C_key / N_0 = +0.5 + 5.23 + 3.01 = +8.74 dB-Hz  (-25.2 dB in 2500 Hz)
   ```

---

### 3. Pre-Heated 0.5 ppm TCXO vs. Dual GPSDO

#### The Pre-Heated 0.5 ppm TCXO Wall
* **Static Offset at 14.070 MHz:** +/- 0.5 x 10^(-6) x 14.07 MHz = **+/- 7.035 Hz** (+/- 14.07 Hz combined TX+RX search window).
* **Short-Term Thermal Drift over 2 Minutes:** Once thermally stabilized, a 0.5 ppm TCXO exhibits an ADEV of sigma_y(120 s) approx 10^(-8), drifting approx **0.14 Hz** in 120 seconds.
* **Consequence:** A 0.14 Hz drift smears a single 8.33 mHz FFT bin across **~17 bins**. Without drift-rate (chirp) tracking, the TCXO hits a hard practical bandwidth floor around **B_TCXO approx 0.1-0.5 Hz**. It is plenty stable for 75 ms dots (0.14 Hz x 0.075 s = 0.01 cycles), but cannot hold phase coherence over minutes without an active tracking loop.

#### Dual GPSDO (Parts-per-Billion Drift & Femtosecond Jitter)
Locking both the transmitter and the RSPdx-R2's 24 MHz external clock input to GPS-disciplined oscillators (sigma_y approx 10^(-11), jitter sigma_t = 100 fs = 10^(-13) s) removes hardware oscillator error completely:

* **Phase Noise Loss at 14.070 MHz:**
  ```text
  sigma_phi = 2 * pi * f_c * sigma_t
            = 2 * pi * (14.07 x 10^6) * (10^(-13))
            = 8.84 urad  (0.0005 degrees)
  ```
  Coherent amplitude loss exp(-sigma_phi^2) = 0.99999999992 (effectively zero).
* **Frequency Stability at 14.070 MHz:**
  ```text
  10^(-11) x 14.07 MHz = 141 uHz  (0.14 mHz)
  ```

However, **two hard physical laws govern narrowing to millihertz or microhertz**:
1. **Fourier Time-Bandwidth Limit (delta_f * T >= 1):** You **cannot** narrow the receiver filter to 1 uHz while transmitting 75 ms dots—a 75 ms dot intrinsically occupies 13.33 Hz, so a 1 uHz filter erases all characters and leaves only the DC carrier. To actually utilize a 1 uHz bandwidth, each integration symbol must last:
   ```text
   T = 1 / 10^(-6) Hz = 1,000,000 seconds = 11.574 days
   ```
2. **The Ionospheric Doppler Wall (Why HF Stops Near 0.1 Hz):** Even with atomic clocks on both ends, a 20,000 km multi-hop 14 MHz ionospheric path reflects off a moving F2 plasma layer. Natural altitude changes and sunrise/sunset terminators impose a **Doppler spread of 0.1 to 1.5 Hz**. On 14 MHz HF, the ionosphere destroys coherent integration beyond ~10 seconds (B_iono approx 0.1 Hz). True millihertz coherent reception (0.5-1 mHz) on Earth requires moving down to the phase-stable **LF/VLF Earth-ionosphere waveguide** (137 kHz or 8.27 kHz, as used by `EbNaut`), or line-of-sight deep-space links.

---

### 4. Exact Sensitivity & Half-World (20,000 km) Transmit Power

#### 20,000 km HF Link Budget (Normal Conditions, 14.070 MHz)
* **Free-Space Path Loss (d = 20,000 km, f = 14.070 MHz):**
  ```text
  FSPL = 20 * log10(20,000) + 20 * log10(14.070) + 32.45
       = 86.02 + 22.97 + 32.45 = 141.44 dB
  ```
* **Real-World Antipodal Ionospheric Path Loss:** Multi-hop D-layer absorption, ground reflections, and fading add ~20-25 dB, partly offset by antipodal Earth-ionosphere spherical ducting, giving a median isotropic path loss of **L_path approx 160.0 dB**.
* **Normal Station Antennas:** Standard half-wave dipoles at both ends (G_tx = +3.0 dBi, G_rx = +3.0 dBi over real ground, minus 1.0 dB total feedline loss => +5.0 dB net antenna gain).
* **Net System Path Loss:**
  ```text
  L_net = 160.0 - 5.0 = 155.0 dB
  ```
  *(Sanity check: On 20m `WSPR`, which decodes at C/N_0 approx +5 dB-Hz, this model predicts P_tx = -151.02 + 5.0 + 155.0 = +9.0 dBm = 7.9 mW—matching real-world 5-10 mW Europe-to-New Zealand contacts.)*

#### Master Precision Comparison Table

All powers are **key-down carrier power** (`P_W = 10^((dBm - 30) / 10)`). Coherent detection rows assume +6.0 dB SNR in the final integration bin for reliable detection; conducted limits use the RSPdx-R2 alone (-157.98 dBm/Hz), while real-world 20,000 km values use the 14 MHz quiet rural floor (-151.02 dBm/Hz).

| Reception Mode & Oscillator | Effective BW (B) / Integration Time | DSP Gain from 6 MSPS (G_p) | Required C_key/N_0 (SNR in 2.5 kHz) | Min RX Signal: RSPdx-R2 Conducted | Min RX Signal: 14 MHz Rural Antenna | Min TX Power for 20,000 km (L_net = 155 dB) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Human Ear** (16 WPM, 75 ms dot, 720 Hz tone, 0.5 ppm TCXO) | 102.4 Hz ERB (75 ms dot) | 47.68 dB | +18.0 dB-Hz (-16.0 dB) | **-139.98 dBm** (10.0 aW) | **-133.02 dBm** (49.9 aW) | **158 mW** (+21.98 dBm) |
| **2. Computer + Viterbi** (Uncoded 16 WPM Morse, 75 ms RRC, pre-heated TCXO) | 13.33 Hz MF (75 ms dot) | 56.53 dB | +14.5 dB-Hz (-19.5 dB) | **-143.48 dBm** (4.49 aW) | **-136.52 dBm** (22.3 aW) | **70.5 mW** (+18.48 dBm) |
| **3. 2-Min FFT + Rate-1/2 LDPC** (75 ms RRC dots, 3.33 bps, drift-tracked TCXO / GPSDO) | 8.33 mHz carrier / 13.33 Hz data (120 s frame) | 88.57 dB (carrier) / 56.53 dB (data) | +8.74 dB-Hz (-25.2 dB) | **-149.24 dBm** (1.19 aW) | **-142.28 dBm** (5.92 aW) | **18.7 mW** (+12.72 dBm) |
| **4. Dual GPSDO — Real HF Ceiling** (Ionosphere Doppler limit, ultra-slow CW) | 0.10 Hz (10 s/symbol) | 77.78 dB | -4.0 dB-Hz (-38.0 dB) | **-161.98 dBm** (63.4 zW) | **-155.02 dBm** (315 zW) | **1.00 mW** (-0.02 dBm) |
| **5. Dual GPSDO — Millihertz Mode** (Phase-stable medium, e.g., LF/VLF or quiet path) | 1.00 mHz (1,000 s approx 16.7 min) | 97.78 dB | -24.0 dB-Hz (-58.0 dB) | **-181.98 dBm** (0.634 zW) | **-175.02 dBm** (3.15 zW) | **9.95 uW** (-20.02 dBm) |
| **6. Dual GPSDO — Microhertz Theoretical Limit** (Zero-Doppler medium only) | 1.00 uHz (10^6 s = 11.57 days) | 127.78 dB | -54.0 dB-Hz (-88.0 dB) | **-211.98 dBm** (0.634 yW) | **-205.02 dBm** (3.15 yW) | **9.95 nW** (-50.02 dBm) |

*(Unit reference: 1 aW = 10^(-18) W, 1 zW = 10^(-21) W, 1 yW = 10^(-24) W. Even at the extreme 3.15 yW microhertz floor, a 14.070 MHz photon carries h * f = 9.32 x 10^(-27) J, so approx 338 photons still strike the antenna every second.)*

#### Practical Power Verdict for Halfway Around the World
Under normal quiet-rural 14 MHz conditions with standard dipoles, reaching 20,000 km requires:

* **~160 mW** for a skilled human ear copying 16 WPM CW (add 10 dB urban-noise/fading margin -> **1.6 W**).
* **~70 mW** using a computer with a soft-decision Viterbi Morse decoder on the exact same transmission.
* **~19 mW** if the 75 ms dot stream is coherent and LDPC-coded over a 2-minute frame.
* **~1 mW** at the practical HF ionospheric coherence ceiling with GPSDOs—and theoretically down to **10 uW** (millihertz, 16.7 min) or **10 nW** (microhertz, 11.6 days) only if the propagation medium itself stays completely free of Doppler drift.

## License
MIT Open Source License

## Have fun
Best regards <br>
Joao Carvalho
