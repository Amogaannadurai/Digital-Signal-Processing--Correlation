# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 
clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');
n=a:1:length(x)+a-1;

figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')

% INPUT SIGNAL 2
b=input('enter the starting y(n)');
y=input('Enter the y(n) sequence');
m=input('enter the ending y(n)');
n1=b:1:length(y)+b-1;

figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')

% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x)
n2=a-m:1:length(out1)+a-m-1;

figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
% DISCRETE CROSS CORRELATED SIGNAL
Out2=conv(x,fliplr(y));

n3=a-m:1:a-m+length(Out2)-1;

figure(4)
stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')

## OUTPUT:
<img width="960" height="540" alt="Screenshot 2026-12-02 184912" src="https://github.com/user-attachments/assets/b90797aa-98bb-49a6-8501-16e81ed8546f" />
<img width="960" height="540" alt="Screenshot 2026-12-03 213444" src="https://github.com/user-attachments/assets/a2daae7e-1c97-4bf6-bb36-65f9da3929c1" />
<img width="960" height="540" alt="Screenshot 2026-12-03 213354" src="https://github.com/user-attachments/assets/d072a3c0-e5cb-40ca-b32a-0b768980434b" />
<img width="960" height="540" alt="Screenshot 2026-12-02 184923" src="https://github.com/user-attachments/assets/19ad1d84-3551-4299-b36c-105f495b0cc7" />


## RESULT:

<img width="1280" height="677" alt="WhatsApp Image 2026-12-14 at 10 54 47 PM" src="https://github.com/user-attachments/assets/9a71bac9-0d04-4197-b8bf-b9b62d7953cc" />
