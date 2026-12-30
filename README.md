# EVALUATION-OF-RADAR-RANGE-USING-SCILAB
Evaluation of Radar Range using SCILAB: This experiment involves simulating the radar range equation using SCILAB to calculate the maximum detection range of a target based on transmitted power, antenna gain, target radar cross-section, and receiver sensitivity. It helps understand the factors affecting radar detection range and performance.
# Aim: 
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results 
through SCILAB programming. 
# Theory: 
The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum 
range at which a radar can detect a target. 
# Procedure 
1. Set Up the Environment: Ensure that SCILAB is installed and properly configured on your system.

2. Open SCILAB: Launch SCILAB and open the SciNotes editor to write the program.

3. Define the Radar Range Equation: Use the radar range equation to calculate the maximum detection range of the radar system.

4. Initialize Input Parameters: Define the radar system parameters such as transmitted power, transmitter gain, receiver gain, radar frequency, radar cross-section and minimum detectable power.

5. Calculate Wavelength: Calculate the wavelength of the transmitted signal using the radar frequency and the speed of light.

6. Calculate Maximum Radar Range: Substitute the given parameters into the radar range equation and calculate the maximum detection range.

7. Execute the Program: Run the SCILAB program and observe the calculated radar range.

8. Display the Output: Display the maximum radar detection range in metres or kilometres.

9. Verify the Result: Analyse the output and study the effect of different radar parameters on the maximum detection range.

CODE:
clc;
clear;
close;

c = 3e8;
lambda = 0.03;
sigma = 1;
Gr = 8;

// GRAPH 1: Maximum Range vs Minimum Detectable Power

Pt = 50;
Gt = 5;
Pmin = [1e-13 1e-12 1e-11 1e-10 1e-9 1e-8];

Rmax1 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax1 = ");
disp(Rmax1);

scf(1);
subplot(2,2,1);
plot(Pmin,Rmax1);
xgrid();
xtitle("Maximum Range vs Minimum Detectable Power","Minimum Detectable Power","Maximum Range");

// GRAPH 2: Maximum Range vs Transmitted Power

Pt = 10:10:100;
Gt = 5;
Pmin = 1e-10;

Rmax2 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax2 = ");
disp(Rmax2);

subplot(2,2,2);
plot(Pt,Rmax2);
xgrid();
xtitle("Maximum Range vs Transmitted Power","Transmitted Power","Maximum Range");

// GRAPH 3: Maximum Range vs Antenna Gain

Pt = 50;
Gt = 1:1:10;
Pmin = 1e-10;

Rmax3 = ((Pt .* Gt .* Gr .* (lambda^2) .* sigma) ./ ((4*%pi)^3 .* Pmin)).^(1/4);

disp("Rmax3 = ");
disp(Rmax3);

subplot(2,2,3);
plot(Gt,Rmax3);
xgrid();
xtitle("Maximum Range vs Antenna Gain","Antenna Gain","Maximum Range");

# TABULATION 
<img width="1600" height="1042" alt="WhatsApp Image 2026-12-29 at 8 17 27 PM" src="https://github.com/user-attachments/assets/f5f4606e-cc3b-41e7-ab61-be0ce34116d2" />


# MODEL GRAPH 
<img width="1568" height="1080" alt="WhatsApp Image 2026-12-29 at 8 18 18 PM" src="https://github.com/user-attachments/assets/88a09405-f136-4dff-b46d-76908c210ac5" />

MARK SPLIT-UP:
<img width="1599" height="814" alt="WhatsApp Image 2026-12-30 at 2 31 01 PM" src="https://github.com/user-attachments/assets/012687e6-3337-4be5-979a-58ca2b3d05b6" />



# RESULT
Hence, frequency division multiplexing is simulated using scilab and multiple signals transmitted simulated using scilab and multiple signals transmitted simultaneously over a single channel using different frequency bands are observed.
