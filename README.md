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
%Name: Sukriti D  Reg No:212225050057

clear all;%clear screen

close all;%close all figure windows

%INPUT SEQUENCE

a=input('enter the starting x(n)');

x=input('enter the x(n) sequence');

n=a:1:length(x)+a-1;

figure(1);

stem(n,x);

xlabel('time');

ylabel('amplitude');

title('input sequence');

%IMPULE SEQUENCE

b=input('enter the starting h(n)');

y=input('enter the h(n) sequence');

m=b:1:length(y)+b-1;

figure(2);

stem(m,y);

xlabel('time');

ylabel('amplitude');

title('impulse response')

%x[n]={6,1,3.5,1,-2,-6,4,5} h[n]={3,1,-2,-6,4,5,-2.5}

%LINEAR CONVOLUTION

z=conv2(x,y);

nl=a+b:1:length(z)+a+b-1;

figure(3);

stem(nl,z);

xlabel('time');

ylabel('amplitude');

title('linear convolution');


## OUTPUT:
<img width="1726" height="880" alt="Screenshot 2026-10-26 114059" src="https://github.com/user-attachments/assets/68e155b3-a744-47bc-9b90-9b0d20fa4498" />
<img width="1726" height="896" alt="Screenshot 2026-10-26 114116" src="https://github.com/user-attachments/assets/651a7015-ba71-4445-bebd-ee9047feba7d" />
<img width="1717" height="882" alt="Screenshot 2026-10-26 114127" src="https://github.com/user-attachments/assets/2219cd5a-2fb3-480d-bf88-f37aa2af1ec6" />


## RESULT:
<img width="1080" height="337" alt="image" src="https://github.com/user-attachments/assets/0335e5d2-2962-4b39-991a-4f846bc07430" />
