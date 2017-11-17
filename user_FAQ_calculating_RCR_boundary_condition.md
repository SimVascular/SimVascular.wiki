# Calculating RCR Boundary Conditions

For the aortic outlet, we will specify a Windkessel RCR boundary condition. There are three elements that make up the Windkessel model: a proximal resistance modeling the viscous resistance of the arterial vasculature just downstream the of the model, a capacitor which models the vessel compliance of all the downstream vasculature, and the distal resistance which models the resistance of the capillaries and venous circulation.

<p align="center">
  <img src="http://simvascular.github.io/clinical/coronary/imgs/windkessel.jpg" alt="RCR Windkessel model"/>
</p>
<p align="center">
  <figcaption>RCR Windkessel model</figcaption>
</p>

Typically, these parameters are tuned so that the pressures in the resulting simulation match patient-specific physiologic conditions. If patient-specific data is available, then these parameters can be tuned so that the simulation outputs match certain clinical targets. This tuning is, in general, not an easy task. Here we provide some general guidelines for selecting a good starting guess for these parameters, but likely you will have to adjust these parameters iteratively until your simulation adequately matches your patient data.

The first step is to calculate a total resistance for your system. This can be done by dividing the mean pressure of your patient with the cardiac output. 

<p align="center">
  <a href="https://www.codecogs.com/eqnedit.php?latex=R_{tot}&space;=&space;\frac{P_{mean}}{Q}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?R_{tot}&space;=&space;\frac{P_{mean}}{Q}" title="R_{tot} = \frac{P_{mean}}{Q}" /></a>
</p>

Make sure the pressure, <a href="https://www.codecogs.com/eqnedit.php?latex=P_{mean}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P_{mean}" title="P_{mean}" /></a>, is in cgs units (dyne/cm<sup>2</sup>) and the cardiac output, <a href="https://www.codecogs.com/eqnedit.php?latex=Q" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Q" title="Q" /></a>, is in (mL/s). For a normal healthy patient, a mean pressure of around 125000 dyne/cm<sup>2</sup> and a cardiac output of around 80 mL/s is appropriate. We now need to split this resistance between R<sub>d</sub> and R<sub>p</sub>. A good rule of thumb is to have the R<sub>d</sub>/R<sub>p</sub> ratio be roughly 10. This is due to the fact that most vascular resistance is packed into the downstream vasculature, where the small capillaries are. So taking our total resistance from earlier, multiply it by 0.91 to get R<sub>d</sub> and 0.09 to get R<sub>p</sub>.

The capacitance has the primary effect of modulating the amplitude of the pressure waveform. Higher values of capacitance will lead to smaller pressure amplitudes. Capacitors model vessel compliance, or the ability for blood vessels to expand and contract in response to blood flow. To get an estimate of what value of capacitance you need to tune your model, it is best to to look at the Windkessel model as a classic RC circuit and look at the behavior of the circuit during diastole. During diastole, the capacitor gets very little inflow from the model, so it starts to discharge. It will discharge at an exponential rate with a time constant equal to RC, and thus the pressure on the capacitor will decay at this exponential rate. With knowledge of R from the previous step, and knowledge of the difference between systolic and diastolic pressure, and considering the heart rate of the patient, one can estimate a value of C that will give the appropriate time constant for the pressure decay. A good starting guess for a typical patient is around 0.001 cm<sup>5</sup>/dyne. You can try this value on a simulation, check the pressure amplitude, and adjust according to what you find. A typical healthy patient has a blood pressure of 120/80, meaning they have a systolic pressure of 120 mmHg and a diastolic pressure of 80 mmHg.

To apply an RCR boundary condition in SimVascular, go to the “Inlet and Outlet Bcs” tab in the Simulations module. Go to the cap which corresponds to your aortic outlet (cap\_aorta_2 in this case) and double click the second box to select a BC Type. From the dropdown menu, select RCR. Now, double click the name of the face to open a dialogue window asking you to specify the parameter values for the Windkessel model. Input your values for R<sub>p</sub>, C, and R<sub>d</sub> in that order, with each entry separated by commas. Input 0 for the “Distal Pressure”. This setting allows you to set an offset pressure at the outlet of the RCR (instead of ground). But in most cases it is safe to select 0 for this.

<p align="center">
  <img src="http://simvascular.github.io/clinical/coronary/imgs/rcr_bc.png" alt="Setting RCR outlet boundary conditions"/>
</p>
<p align="center">
  <figcaption>Setting RCR outlet boundary conditions</figcaption>
</p>

In the case for when you have multiple aortic outlets, we can split the resistances and capacitances according to the rules for a parallel circuit and the area of the corresponding outlet. Typically, we assume that outlets with larger cross sectional area will have less resistance the smaller outlets. With knowledge of the total vascular resistance computed earlier, one can compute the resistance for a given outlet i by the following expression:


<p align="center">
  <a href="https://www.codecogs.com/eqnedit.php?latex=R_{i}&space;=&space;\frac{\sum{}_{j}A_{j}}{A_{i}}R_{tot}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?R_{i}&space;=&space;\frac{\sum{}_{j}A_{j}}{A_{i}}R_{tot}" title="R_{i} = \frac{\sum{}_{j}A_{j}}{A_{i}}R_{tot}" /></a>
</p>


Where <a href="https://www.codecogs.com/eqnedit.php?latex=\sum{}_{j}A_{j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum{}_{j}A_{j}" title="\sum{}_{j}A_{j}" /></a> is the sum of all the areas of the aortic outlets and <a href="https://www.codecogs.com/eqnedit.php?latex=A_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A_i" title="A_i" /></a> is the area of the specific outlet you want to find the resistance for. To find the capacitance for a particular outlet, multiply this number by the inverse of the area scaling <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{A_{i}}{\sum{}_{j}A_{j}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{A_{i}}{\sum{}_{j}A_{j}}" title="\frac{A_{i}}{\sum{}_{j}A_{j}}" /></a>. If you use the rules of parallel resistors and parallel capacitors, you will find that the above factors result in the total resistance and capacitance being unchanged.
