# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
```
%Name : Altrin Ahas A
%Register Number : 212223050004
clc;
clear all;
close all;

% Input sequence x(n)
a = input('Enter the starting x(n): ');
x = input('Enter the x(n) sequence: ');
n = a:a+length(x)-1;

figure(1);
stem(n,x);
xlabel('Time');
ylabel('Amplitude');
title('Input Sequence x(n)');

% Impulse sequence h(n)
b = input('Enter the starting h(n): ');
h = input('Enter the h(n) sequence: ');
m = b:b+length(h)-1;

figure(2);
stem(m,h);
xlabel('Time');
ylabel('Amplitude');
title('Impulse Response h(n)');

% Linear convolution
y = conv(x,h);
n1 = a+b:a+b+length(y)-1;

figure(3);
stem(n1,y);
xlabel('Time');
ylabel('Amplitude');
title('Linear Convolution');

disp('Linear convolution output y(n):');
disp(y);
```

## OUTPUT:
<img width="1366" height="768" alt="dsp_exp1_" src="https://github.com/user-attachments/assets/a5e8ac95-7f2f-49df-aeef-1380d1da3fd8" />


## RESULT:
Thus, the linear convolution of the given sequences x[n] and h[n] was performed using MATLAB. The output sequence was obtained and verified successfully.

Output:

y[n] = [9, 4.5, 15.8, 5.65, 23.75, 33.45, 3.55, 82, 39.4, 14.8, 4.4, 48.5, 50, 2, -1].

