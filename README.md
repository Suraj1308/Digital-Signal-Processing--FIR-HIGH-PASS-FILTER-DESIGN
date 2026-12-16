# Digital-Signal-Processing--FIR-Low-PASS-FILTER-DESIGN
## AIM:
To generate design of low pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the hIGH Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
```
clc; % clear screen
clear all; % clear screen
close all; % close all figure windows
wc=input('enter the value of cut off frequency'); 
N=input('enter the value of filter'); 
alpha=(N-1)/2; 
eps=0.001; 
%High Pass Filter Coefficient
n=0:1:N-1; 
hd=sin(wc*(n-alpha+eps))-sin((n-alpha+eps)./(pi*(n-alpha+eps))
%Blackman Window Sequence  
n=0:1:N-1;  
wh=0.42-0.5*cos((2*pi*n)/(N-1))+0.08*cos((4*pi*n)/(N-1)) 
hn=hd.*wh 
% Plot the high Pass Filter with Blackman Window Technique
w=0:0.01:pi; 
h=freqz(hn,1,w); 
plot(w/pi,abs(h),'blue');
```

## OUTPUT:
<img width="696" height="612" alt="image" src="https://github.com/user-attachments/assets/357606b0-fcd4-41bd-afcd-c795abb3dfd5" />

## RESULT:
<img width="4080" height="2288" alt="image" src="https://github.com/user-attachments/assets/c147c2be-d101-4ff6-acbb-7dfaf968fc9b" />


