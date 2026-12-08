# FIR-FILTER-DESIGN
# EXP 4e: Design-of-FIR-Digital-Filter-using-Barlett-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Barlett-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```

clc;
close;

// Get input values
M = input('Enter the Odd Filter Length = ');
Wc = input('Enter the Digital Cut off frequency = ');

// Calculate center value
alpha = (M - 1)/2;

// Ideal Low Pass Filter coefficients
for n = 1:M
    if (n == alpha + 1) then
        hd(n) = Wc/%pi;
    else
        hd(n) = sin(Wc*((n-1)-alpha)) / (((n-1)-alpha)*%pi);
    end
end

// Bartlett Window
for n = 1:M
    W(n) = 1 - (2*abs((n-1)-((M-1)/2))/(M-1));
end

// Windowing method
h = hd .* W;

disp(h, 'Filter Coefficients are');

// Frequency response
[hzm, fr] = frmag(h, 256);

// Magnitude response
subplot(2,1,1);
plot(2*fr, hzm);
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude');
title('Frequency Response of FIR LPF using Bartlett Window');

// Magnitude response in dB
hzm_dB = 20*log10(hzm);

subplot(2,1,2);
plot(2*fr, hzm_dB);
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude in dB');
title('Frequency Response of FIR LPF using Bartlett Window');
```

# MANUAL CALCULATION:

<img width="911" height="1599" alt="image" src="https://github.com/user-attachments/assets/4403c08d-69ae-4b68-b9ed-07422b9f46ea" />

<img width="962" height="1600" alt="image" src="https://github.com/user-attachments/assets/652502c7-f1e2-423f-9c48-80f941ba4ca5" />

<img width="1049" height="1600" alt="image" src="https://github.com/user-attachments/assets/a58764ca-f18f-408d-9582-fd9e0479709e" />

# OUTPUT: 


# RESULT: 

Thus design of low pass FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND pass FIR digital filter using-Barlettr-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND STOP FIR digital filter using-Barlett-Window waveforms were plotted and output was verified.
