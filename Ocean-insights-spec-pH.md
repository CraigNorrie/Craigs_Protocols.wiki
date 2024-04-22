Written by NWFSC OA group September 2014, updated March 2022 by Eileen Bates and Miranda Roethler, updated May 2024 by Craig Norrie

# Required materials
* Water bath set to 25 °C
* M-cresol purple dye
* 30 mL Cuvettes 
* P100 pipette and (lots of) tips

# Initial setup 1-2 hours before running samples

1. Plug in and turn on spectrophotometer (spec) light and water bath <Br>
     a. Toggle switch is on the blue box<Br>
2. Prepare data file<Br>
a. Open the "Craig_spec_data_template.xls" file<Br>
b. Immediately save as with todays date (yyyymmdd) in appropriate project folder<Br>
c. Make sure that the dye batch date and vial letter in cell A1 of the "pH Sheet" worksheet match the m-cresol purple vial that you are using. This ensures that the correction coefficients for the effects of m-cresol purple on sample pH (columns U and V) are correct.<Br>
3. Fill cuvettes with samples and place into numbered bag.<Br>
a. Use power pipette with 100 ml attachment to fill the cuvettes. Ensure that the cuvette is totally full (including necks) and no air bubbles are present. It is correctly filled when a little water squirts you when you put in the last white cap. <Br>
b. Enter the sample number and bag number on the first page of the spreadsheet. <Br>
c. The water bath in the JPG lab fits about 8 cuvettes<Br>
4. Allow cuvettes to warm to 25 °C for at least 30 minutes
a. If analysing more than 8 samples after analysing the first cuvette refill with next sample and allow this to warm while doing the others. 

# Set up Oceanview software
The programme will open showing the spectrum intensity over all wavelengths
5. Ensure the spectrum is in range and is not flat. This should already be the case, but if it isn't it can be adjusted by moving the dial on the attenuator. The attenuator is the smallscrew sticking up on top of the light box. The spectrum should look like the image below. <Br> 
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/5362e458-2e5b-4dec-8c28-353a871d908a)
<Br>
6. Create a new absorbance spectrum by clicking the top left: <Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/c1ac8287-06e5-43f0-8842-c317e2ad6519)<Br>
7. Click Absorbance (Concentration)
8. Click Absorbance only
9. Set the integration time so that the spectrum is close to but below the blue line. Around 5000 works well<Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/d4f1db43-686d-46c1-951d-efc08bb8ffe5)<Br>
10. Set the scans to average to 50, and the boxcar width to 3. Click next.
### Create reference spectrum
11. Ensure that the spec is sealed and no light can enter. 
12. Watch the progress bar go from 0 to 100 twice. Click The light bulb. Click next
11. Open the spec and switch the black switch so it is covering the light source. Watch the progress bar go from 0 to 100 twice. Click the black light bulb. Click finish. Switch the switch again <Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/361f4934-b16d-4b6d-af09-13101df55aad)<Br>
12. Go to the tab that says "AbsorbanceView_[some number]. Close the tab that says "View_[some numebr]<Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/448e6a2a-cd14-4812-93ac-0d33d463d78a)<Br>
13. Click the “scale graph to fill window” button to get a better view <Br>
The spectrum will have peaks at both ends, but should be relatively flat from 400-900. The wavelengths we’ll be using are 434,578, and 730, so it’s mostly critical that this reference spectrum is at 0 through those. Normally 434 is the only problematic one, and this is where you might have to mess around with integration time, scans to average, and boxcar width to get a spectrum that doesn’t move around at 434 wavelength. You can click on the graph and a blue vertical line will appear—you can move this by clicking or by changing the wavelength number in the box below, and it will tell you the absorbance measure that is read for that wavelength. Generally I set this to 434 and ensure it’s 0. 
14. After some time passes (5-10 minutes, depending on how long the light has been on), the emission spectrum of the light changes, becoming non-zero and noisy, especially at the lower wavelengths. Since lower wavelengths are important for our purposes (absorbance at 434 nm is vital for accurate pH calculations with m-cresol purple), it is necessary to recalibrate the light frequently between samples (every 5-10 minutes). <Br>There are lightbulb button in the upper right area of the screen where you can retake the light and dark reference spectrum measurements as needed, which is a good idea because light levels will change over time (even short time!)

# Run samples

15. Get the m-cresol purple dye out of the fridge right before running samples, no need to warm the dye.
16. Set the volume on the micro-pipettor to 30 uL (or whatever volume – make sure that the "final dye concentration per shot" value in column G on the Excel sheet is correct- knowing the concentration of the dye from the vial and that the volume of a cuvette is about 30 mL).
17. Remove cuvette from water bath and dry the sides (rounded surfaces) with a paper towel and wipe the ends (flat sides that light shines through) gently with a Kimwipe. ***Be very careful with the ends, we don't want any scratches interfering with the light path.***
18. Place the cuvette in the chamber right up against the toggle-shutter with the cuvette ports angled straight up.  Recover the cuvette chamber.
19. Watch the progress bar go from 0 to 100 % twice. Copy the blank absorbance spectrum by clicking the “copy data to clipboard” button (highlighted here). 
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/f828bbf2-8c81-4b6d-b19a-19658b1b753b)
20. Paste the blank absorbance spectrum into the first 2 columns (light blue) on the worksheet that corresponds to your sample in the Excel file. Ctrl + v works well. Ensure that there are 5 decimal places at least.<Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/e36e46a6-9711-40d9-8cdf-5dcbfddacb8b)<Br>
21. Remove the cuvette from the holder, uncap a port, remove 30 µl of sample with the micro-pipettor, eject the tip/seawater into the waste, get a clean tip, and inject the same amount of dye into the sample.<Br>Put the tip right down into the cuvette so that the dye doesn't linger in the port-you can also refill and empty the pipette several times while the tip is in the cuvette sample to try and mix the dye around in the sample). <Br>Re-cap the cuvette and gently invert it 2-3 times to mix the dye.  A small bubble is normal, it will help mix.
22. Replace the cuvette in the holder exactly how it was placed for the blank. Recover the cuvette chamber. Watch the progress bar go from 0 to 100% twice and copy the absorbance values again. 
23. Paste the absorbance spectrum and paste it into columns C and D (violet) of the Excel worksheet corresponding to your sample. <Br>
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/ba460e4a-bf67-46c4-81d7-2ba1c175006c)<Br> Check that these values are in the appropriate columns on the "pH sheet" sheet. 
24. If you are collecting double dye-shot data for dye characterization, add another shot of dye and copy and paste the absorbance spectrum into columns E and F (magenta) of the Excel worksheet.This is the step you need to do for each batch of dye do you can set that batch specific correction factor for your measurements. If your experiment needs to start before you do this, you can add that correction factor into the excel sheet later

# Final calculations and clean up
25. Turn off the light and waterbath and close the Oceanview software. Make sure to remove the final sample from the cuvette holder. 
26. The contents of the cuvettes can go down the drain. Rinse each cuvette (including the outside) 3 times with distilled water and place them back in the basket to dry. Rinse the plugs as well.
27. Put the plastic bags somewhere to dry.
28. If the absorbance values did not automatically paste into the "pH sheet" tab then copy and paste these values into this sheet in the appropriate columns. You’ll have to paste special and then “paste as values” and this is where you’ll actually see the pH measurements that come from the spec. These are all for 25C, so they will have to be adjusted for temperature using Seacarb in R (which requires salinity and alkalinity)
29. You can use the shiny app developed by NWFSC OA group to quickly and easily visualize your results. 
