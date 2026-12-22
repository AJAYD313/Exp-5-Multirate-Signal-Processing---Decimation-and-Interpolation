# Multirate Signal Processing- Decimation and Interpolation
#          Multirate Signal Processing- Decimation and Interpolation
# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation
```
clc;
clear;
scf(1);
clf();

// Input signal
Fs = 8000;
M = 2;
t = (0:799)/Fs;
x = sin(2*%pi*500*t) + 0.5*sin(2*%pi*3000*t);

// Low-pass filtering
h = wfir("lp", 65, [0.5/M 0], "hm", [0 0]);
h = h/sum(h);
xf = conv(x, h, "same");

// Decimation
xd = xf(1:M:$);

// Time axis
ms = 1000*t;
md = ms(1:M:$);
i = find((ms>=10) & (ms<=14));
j = find((md>=10) & (md<=14));

// Original signal
subplot(2,1,1);
plot(ms(i), x(i), "b-o");
xtitle("Original Signal", "Time (ms)", "Amplitude");
xgrid();

// Decimated signal
subplot(2,1,2);
plot(md(j), xd(j), "r-o");
xtitle("Decimated Signal", "Time (ms)", "Amplitude");
xgrid();
```
# PROGRAM for Interpolation
```
clc;
clear;
scf(2);
clf();

// Input signal
Fs = 4000;
L = 2;
t = (0:399)/Fs;
x = sin(2*%pi*500*t);

// Zero insertion
u = zeros(1, L*length(x));
u(1:L:$) = x;

// Low-pass filtering
h = wfir("lp", 65, [0.5/L 0], "hm", [0 0]);
h = h/sum(h);

// Interpolation
y = conv(u, L*h, "same");

// Time axis
ms = 1000*t;
mi = 1000*(0:length(y)-1)/(L*Fs);
i = find((ms>=10) & (ms<=14));
j = find((mi>=10) & (mi<=14));

// Original signal
subplot(3,1,1);
plot(ms(i), x(i), "b-o");
xtitle("Original Signal", "Time (ms)", "Amplitude");
xgrid();

// Zero insertion
subplot(3,1,2);
plot2d3(mi(j), u(j), 2);
xtitle("Zero Insertion", "Time (ms)", "Amplitude");
xgrid();

// Interpolated signal
subplot(3,1,3);
plot(mi(j), y(j), "r-o");
xtitle("Interpolated Signal", "Time (ms)", "Amplitude");
xgrid();
```
# OUTPUT and spectrum for Decimation

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/94790842-0873-49f1-98d7-61ff19b83274" />

# OUTPUT and spectrum for Interpolation
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/533e79b5-13dd-431c-bc73-c13b737fa42e" />

# RESULT
Thus, decimation and interpolation were performed on discrete-time signals. The sampling frequency was reduced from 8000 Hz to 4000 Hz during decimation and increased from 4000 Hz to 8000 Hz during interpolation. The corresponding output waveforms were numerically verified.
