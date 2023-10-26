# Calibration of Presens Sensors (DP-PSt7-10-L2.5-ST10-YOP)
Written by Lindsay Alma--June 2017 <br>
Updated Craig Norrie July 2023 <br>
<br>
**Calibration needs to be performed at least once a week**<br>
This calibration sets the curve between 100% oxygen saturation and 0% oxygen saturation

## Supplies

* 200µl pipette and tips
* Balance
* Weigh boats
* sodium sulfide (s) (Na₂SO3).[Purchase link](http://www.sigmaaldrich.com/catalog/product/sigald/s0505?lang=en&region=USc ). [MSDS](http://www.sigmaaldrich.com/MSDS/MSDS/DisplayMSDSPage.do?country=US&language=en&productNumber=S0505&brand=SIGALD&PageToGoToURL=http%3A%2F%2Fwww.sigmaaldrich.com%2Fcatalog%2Fproduct%2Fsigald%2Fs0505%3Flang%3Den )
* Cobalt Standard for ICP (l) (Co(NO3)2). [Buy](http://www.sigmaaldrich.com/catalog/product/sial/30329?lang=en&region=US ). [MSDS](http://www.sigmaaldrich.com/MSDS/MSDS/DisplayMSDSPage.do?country=US&language=en&productNumber=30329&brand=SIAL&PageToGoToURL=http%3A%2F%2Fwww.sigmaaldrich.com%2Fcatalog%2Fproduct%2Fsial%2F30329%3Flang%3Den )
* 2 clean 250 ml glass bottles with caps
* Fresh sea water
* DI water

## Preparing calibration solutions

### Preparing the 100% oxygen (cal 100) solution

1. Use tape to label one 250 ml bottle with “Cal 100”
2. Fill the bottle with fresh seawater (or tap water), being sure not to cause excess turbidity when pouring the water<br>
                      a. Excess turbidity or bubbles in the water will cause the water’s oxygen level to be super-saturated (over 100% saturation)
3. Leave the bottle open overnight, and water will equilibrate to 100%

### Preparing 0% oxygen (Cal 0) solution

1. Wear safety glasses and gloves
2. Use tape to label one 250 ml bottle with “Cal 0”
3. Fill the bottle with 200 ml of DI water
4. Measure out 2 g of sodium sulfide using a weigh boat and scale, making sure to weigh the weigh the boat and zero out the scale before you add the salt
5. Add the sodium sulfide salt to the water
6. Add 100 µl of Cobalt Standard for ICP
7. Close the bottle tightly, and gently shake it until all the salt dissolves<br>
<br>
_**The water becomes oxygen-free due to a chemical reaction of oxygen with Na2SO3. Cobalt is used as catalyst to accelerate and complete the reaction of sulfite with oxygen.**_

## Calibrating the sensors
1. Install the temperature and oxygen sensors onto the PreSens 10 channel box
2. Carefully remove the caps from the oxygen sensors and store the caps in a safe place
3. Rinse each sensor with DI water and dry with a soft kim wipe
4. Go to the measurements tap <br>
    a. Click create new measurement<br>
    b. Create a calibration measurement <br>
    c. Give the calibration a name e.g. cal_07062023 
5. Go to management tab
    a. Using the “Ctrl” button on your computer, highlight the sensors you want to calibrate <br>
    b. Assign these sensors to the previously created calibration measurement (step 3c)<br>
    c. Click "calibrate" at the top of the management tab
6. Carefully place the temperature and oxygen sensors that you are calibrating into the “Cal 0” solution, with the oxygen sensor at a 90° angle to the bottom of the bottle <br>
     a. If you are calibrating more than 1 sensor at once, make sure the optical wires on the oxygen sensors are not crossing, as they will cause interference to each other
!<img src="(https://github.com/CraigNorrie/Wiki/assets/42049924/7bdf3869-5db2-48c8-b8d8-a144fccca1d4" width=50% height=50%>
7. Wait 2-6 minutes, until the temperature and phase values have stabilized
8. Press the “Apply” button beneath the cal 0 column
9. Remove the sensors from the cal 0 solution and rinse them thoroughly with DI water
10. Place the sensors in the same fashion into the cal 100 solution
11. Wait for the temperature and phase values to stabilize
12. Press the “apply” button beneath the cal second column
13. Repeat this process for all sensors
14. Press “save” on the calibration menu
15. Thoroughly rinse the sensors with DI water, replace the caps, and store the sensors properly <br>
<br>
**To verify proper calibration, go to the “live view” tab and place the sensors in the cal 0 solution--oxygen levels should stabilize to 0± 1% within 1 minute. Rinse sensors in DI water, and place them into the cal 100 solution--oxygen levels should stabilize to 100± 2% within 2-6 minutes.



