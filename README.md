# Frequency-Division-Multiplexing-FDM

---

### Aim:

To simulate Frequency Division Multiplexing (FDM) and Demultiplexing in Scilab by generating six message signals, modulating them onto distinct carrier frequencies using amplitude modulation, combining them into a composite FDM signal, and recovering each original signal through coherent demodulation and filtering to verify proper separation.

---

### Apparatus Required:

- Computer with SCILAB software installed

---

### Theory:

Frequency Division Multiplexing (FDM) is a technique in which multiple message signals are transmitted simultaneously over a single communication channel by assigning each signal a unique carrier frequency. Each message is modulated with its respective carrier so that their frequency bands do not overlap. These modulated signals are then combined to form a single multiplexed signal for transmission. At the receiver end, the signal is demultiplexed by using the same carrier frequencies for demodulation, followed by low-pass filtering to recover the original baseband signals. FDM is widely used in radio broadcasting, cable television, and satellite communication systems where efficient bandwidth utilization is essential.

---

### Algorithm:

1. Initialize the simulation environment by clearing variables, closing all figures, and defining the sampling frequency and time vector.
2. Generate six message signals of different frequencies by creating sine waves using the time vector.
3. Assign six different carrier frequencies that are sufficiently spaced apart to avoid overlapping during multiplexing.
4. Modulate each message signal using Amplitude Modulation by multiplying each message with its corresponding cosine carrier.
5. Add all modulated signals to form a single composite Frequency Division Multiplexed (FDM) signal.
6. Display the original message signals using subplots for visual reference.
7. Display the combined FDM signal which contains all six channels transmitted together.
8. Design a low-pass FIR filter using a window method to extract the baseband message after demodulation.
9. Demodulate each channel by multiplying the FDM signal with its corresponding carrier and passing the product through the low-pass filter.
10. Plot all recovered signals to verify that each demultiplexed output matches its corresponding original message.

---

### Program:

```sci
clc;clear;close;

fs = 58400;
t = 0:1/fs:0.03;

m1 = 5.5*sin(2*%pi*429*t);
m2 = 5.6*sin(2*%pi*439*t);
m3 = 5.7*sin(2*%pi*449*t);
m4 = 5.8*sin(2*%pi*459*t);
m5 = 5.9*sin(2*%pi*469*t);
m6 = 6*sin(2*%pi*479*t);

fc = [4290 4390 4490 4590 4690 4790];

c1 = 11*cos(2*%pi*fc(1)*t);
c2 = 11.2*cos(2*%pi*fc(2)*t);
c3 = 11.4*cos(2*%pi*fc(3)*t);
c4 = 11.6*cos(2*%pi*fc(4)*t);
c5 = 11.8*cos(2*%pi*fc(5)*t);
c6 = 12*cos(2*%pi*fc(6)*t);

s1 = m1 .* c1;
s2 = m2 .* c2;
s3 = m3 .* c3;
s4 = m4 .* c4;
s5 = m5 .* c5;
s6 = m6 .* c6;

s = s1 + s2 + s3 + s4 + s5 + s6;

d1 = 2 * s .* c1;
d2 = 2 * s .* c2;
d3 = 2 * s .* c3;
d4 = 2 * s .* c4;
d5 = 2 * s .* c5;
d6 = 2 * s .* c6;

cutoff = 585;  

function y = fft_lowpass(x, cutoff, fs)
    N = length(x);
    X = fft(x);
    f = (0:N-1)*(fs/N);
    mask = (f <= cutoff);

    Y = X .* mask;
    y = real(ifft(Y));
endfunction

r1 = fft_lowpass(d1, cutoff, fs);
r2 = fft_lowpass(d2, cutoff, fs);
r3 = fft_lowpass(d3, cutoff, fs);
r4 = fft_lowpass(d4, cutoff, fs);
r5 = fft_lowpass(d5, cutoff, fs);
r6 = fft_lowpass(d6, cutoff, fs);

scf(1); clf;

subplot(6,2,1);  plot(t, m1);
subplot(6,2,3);  plot(t, m2);
subplot(6,2,5);  plot(t, m3);
subplot(6,2,7); plot(t, m4);
subplot(6,2,9); plot(t, m5);
subplot(6,2,11); plot(t, m6);

subplot(6,2,2);  plot(t, r1);
subplot(6,2,4);  plot(t, r2);
subplot(6,2,6);  plot(t, r3);
subplot(6,2,8); plot(t, r4);
subplot(6,2,10); plot(t, r5);
subplot(6,2,12); plot(t, r6);

scf(2); clf;
subplot(1,1,1);  plot(t, s);title("FDM Signal");

```

---

### Output Waveform:

<img width="1913" height="1135" alt="image" src="https://github.com/user-attachments/assets/93cc0377-5e48-41c6-b199-0e8fc0a97829" />


<img width="1845" height="1019" alt="image" src="https://github.com/user-attachments/assets/546b0637-af68-4a0c-92d3-ed70f993bfdb" />

---

### Tabulation:

![WhatsApp Image 2025-12-04 at 10 46 56 AM](https://github.com/user-attachments/assets/467a9fa1-5f73-4b8e-96ac-405357d479ee)

![WhatsApp Image 2025-12-04 at 10 47 08 AM](https://github.com/user-attachments/assets/e9a10479-c464-4516-a8b1-8eab60b6a4bb)





---

### Result:

FDM and demultiplexing of six message signals were successfully implemented in Scilab. All signals were clearly multiplexed using different carriers and accurately recovered through demodulation and filtering, confirming correct system operation.
