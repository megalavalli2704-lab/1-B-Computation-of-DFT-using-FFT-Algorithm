# EXPT 1b: Computation-of-DFT-using-FFT-ALGORITHM

## AIM
To perform and verify DFT using FFT-ALGORITHM by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 
### DFT FFT-ALGORITHM

    INDIRECT METHOD:

    clc;
    clear;
    clf;
    
    xn = [1,2,3,4,4,3,2,1];
    N = length(xn);
    n = 0:N-1;
    
    Xk = fft(xn);
    
    disp("FFT output:");
    disp(Xk);
    
    K = 0:N-1;
    magnitude = abs(Xk);
    phase = atan(imag(Xk), real(Xk));
    
    y = ifft(Xk);
    
    subplot(2,2,1);
    plot2d3(n, xn);
    xtitle("Input Sequence", "n", "x(n)");
    
    subplot(2,2,2);
    plot2d3(K, magnitude);
    xtitle("Magnitude Spectrum", "k", "|X(k)|");
    
    subplot(2,2,3);
    plot2d3(K, phase);
    xtitle("Phase Spectrum", "k", "Phase (radians)");
    
    subplot(2,2,4);
    plot2d3(n, real(y));
    xtitle("Inverse FFT Output", "n", "x(n)");



 

### CALCULATIONS:
<img width="1728" height="2879" alt="WhatsApp Image 2026-12-08 at 9 28 11 PM" src="https://github.com/user-attachments/assets/a038e196-07b5-4873-8966-3c33672ed414" />
<img width="1728" height="2914" alt="WhatsApp Image 2026-12-08 at 9 28 11 PM (1)" src="https://github.com/user-attachments/assets/570bfc8a-1677-453d-b934-570deee430f7" />
<img width="1728" height="2901" alt="WhatsApp Image 2026-12-08 at 9 28 12 PM" src="https://github.com/user-attachments/assets/2eefff76-507d-437a-93eb-a9dbbd190757" />

<img width="740" height="1280" alt="WhatsApp Image 2026-12-08 at 9 28 04 PM" src="https://github.com/user-attachments/assets/d312b6c4-5152-44b2-885b-8b7c9c4ae096" />

<img width="746" height="1280" alt="WhatsApp Image 2026-12-08 at 9 28 05 PM" src="https://github.com/user-attachments/assets/9e2704df-e388-4bf6-ab36-72db7850f235" />
<img width="854" height="1280" alt="WhatsApp Image 2026-12-08 at 9 28 06 PM" src="https://github.com/user-attachments/assets/800ef68d-595b-41da-9cd5-8842f79edef4" />


## RESULT:
Thus,  DFT using FFT-ALGORITHM for two given sequences were performed and its result was verified.

