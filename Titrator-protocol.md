Protocol to use the Mettler Toledo T5 titrator in UW Padilla Gamino Lab

# Daily startup procedures 
## Check reagents
1. Check that tripour of water is full of DI water (from room 186, black hose to left of sink)
2. Check the volume of HCl in the amber bottle. You will need at least 50mL to process a single sample (30mL for initial purging procedure and ~5mL for each subsequent sample).
3. Swirl the HCL amber bottle to mix the acid with any droplets that may have condensed onto the glass.
4. Check the hose in the HCL amber bottle to ensure it reaches the bottom of the bottle.
5. Uncap the HCL bottle. Remember to re-cap it at the end of the day!! <Br>
6. Create a folder with todays date in the alkalinity folder (_yyyymmdd_)

_**IMPORTANT**_: If the volume of HCl is below the halfway mark, please submit a purchase request for more acid, as there is significant lead time for receiving new orders of HCl.

## Start LabX Software, Titrator, and Rondolino
1. Turn the titrator on (button on front of cube). <Br>
      a. If the titrator won’t connect to the computer (you get the “connecting to LabX” screen for a long time), restart the computer
2. Open LabX.
3. Turn the Rondolino on (switch on rear, lower right). It will perform a brief system check, where the probes will raise, and the carousel will rotate, before returning the probes and carousel to their original positions.
4. Press “ok” on the touchscreen module for every probe/instrument detected.
5. If a sample cup is not already present, press the left blue button on top of the Rondolino (rotates carousel 180˚) and place an empty cup for HCL at position 0. Rotate the carousel back to position 0. <Br>
_Tip_: if no rotation occurs, check the wire connections at the back of the Rondolino.

## Prepare the Titrator
1. Examine all red tubing for bubbles. Any bubbles must be removed to ensure accurate volume measurements during titrations.
2. Use a Kimwipe to wipe off the water rinse tube
3. Add cups to positions 1 and 2. 
4. On labX start the method titled BURETTE RINSE. This will do three cycles of pushing hcl through the titrator. (or, On the titrator touchscreen, select Manual > Burette Rinse, accept the defaults and push START.)
5. Agitate the tubing by flicking or lightly tapping areas with bubbles to aid their expulsion. Use cellphone flashlight behind the tubing to check for bubbles.
6. At the end of the cycle, the cup in position 1 should have pure HCl and the cup in position 2 should have pure DI water. 
7. Press Manual > Sample Changer > Move to position > 1 on the touchscreen to raise the sample changer head. Dump the HCl back into the bottle. Wipe down the titration head with a kimwipe (this is important to get water off it before it starts filling another hcl cup).
8. Repeat steps 1-3 until all bubbles are purged.
9. Rinse the acid cup with DI water and leave inverted on drying rack above sink when finished.

# Measure CRMs (CO2 Reference Materials) and Calibrate the pH probe if nescasary - Do this once a week at least

## Measure CRMs
This is to ensure precision of the titrations <Br>
_**CAUTION:**_ CRMs are poisoned with mercury (II) chloride (<1%) and should be handled with care! Wear gloves. No food and drink in lab

1. Open LabX. Under the methods tab, single-click “Titration” and click “Start task” at the top of the screen. Select T5 (our titrator)
2. Carefully open the small gray cap on the pH probe, add KCl if needed; the liquid inside the pH probe should be within or above the frosted glass portion.
3. Insert the probe behind the Temperature Sensor and either across from, or in front of the acid line. _The stirrer stirs clockwise, so in order to get accurate readings, the acid line should not be directly behind the pH probe_.
4. Enter the number of samples you wish to run (3 samples – 1 junk and 2 CRMs).
5. Take the sample cups ‘Junk Seawater’, ‘CRM 1’, and ‘CRM 2’ and a serological pipette and pipettor to the scale
6. Type the sample names into the spaces in labx (“JUNK”, “CRM1”, and “CRM2”.
7. Add between 59-61 g of seawater into the ‘Junk Seawater’ cup. This is a backup in case any bubbles were missed during titrator preparation. Record the mass. This does not need to be perfectly accurate
8. For each sample, record the batch number of the CRM. Carefully pipette between 59-61 g of CRM into each CRM cup. Record the masses in LabX. In hot weather try and do this relatively quickly to avoid evaporation impacting the weights. 
9. Place the ‘Junk Seawater’ sample in position 1, and ‘CRM 1’ and ‘CRM 2’ in positions 2 and 3 respectively.
10. Click ok on the task editor to start the titratration

## Process the results - R script
1. Once titration has completed open the data tab, then Results sets to the left. Select Last 24 hours, and click on the "Titration" run that was just completed and select Export result set > Titration. Then select Export result set > Mass. Data will be exported to the alkalinity_data folder. Click to this folder, then move the two files to the folder with todays date you created earlier (_yyyymmdd_).
2. Open the "pHCalibration.csv" file in the alkalinity data folder, copy and paste the values from the previous pH calibration but change the date to todays data in yymmdd format. Make a note that you are using previous calibration data. 
2. Once the titration of all samples is completed, the output files will be saved onto the alkalinity data folder as "Silbiger TA (EP)r1” followed by today’s date. Copy these files into today’s date folder.
3. Dispose of the CRM samples in the toxic waste container. Rinse with DI water and discard into the toxic waste container again to ensure no mercuric acid goes down the drain.
4. Open the "Mass" csv from todays date.
5. Create a new salinity file within todays folder (named “Salinity_[todays date].csv”) <br>
a. Create two columns titled “SampleID” and “salinity”<br>
b. Copy the sample names from the "Mass" csv a into the SampleID column <br>
c. Enter salinity values that match the batch number on the CRM bottle. Salinity values can be found [here](https://www.nodc.noaa.gov/ocads/oceans/Dickson_CRM/batches.html). Assume 29.0 for junk sample
6. Open the R script **NAME AN LINK** update the date to todays date and ensure that the titrant batch constants are correct **DETAIL**
7. Run the whole script. An output file called “TA_Output_YYYYMMDD.csv” will be created in today’s folder
8. Open the “TA_Output_YYYYMMDD_CRM.csv” and enter the Batch number and alkalinity value of the batch in a new line. Make two rows for the “CRM 1 Error” and “CRM 2 Error”. The CRM values can also be found [here](https://www.nodc.noaa.gov/ocads/oceans/Dickson_CRM/batches.html)with the salinity data
9 Calculate error. Error = (CRM Alkalinity - Batch alkalinity)/Batch alkalinity*100. An error of 1% or less is acceptable. 
10. If the error is above 1%, run pH calibration and re measure CRMs.
11. If all good, create a folder within todays date titled CRM and place all the CRM data into this folder
_**IMPORTANT**_: If CRM is running low, please submit a purchase request for more, as there is significant lead time for receiving new orders.

## Process the results - Shiny Aapp
1. Once titration has completed open the data tab, then Results sets to the left. Select Last 24 hours, and click on the "Titration" run that was just completed and select Export result set > Titration. Then select Export result set > Mass. Data will be exported to the alkalinity_data folder. Click to this folder, then move the two files to the folder with todays date you created earlier (_yyyymmdd_).
3. Open the "Mass" csv from todays date.
4. Create a new salinity file within todays folder (named “Salinity_[todays date].csv”) <br>
a. Create two columns titled “SampleID” and “salinity”<br>
b. Copy the sample names from the "Mass" csv a into the SampleID column <br>
c. Enter salinity values that match the batch number on the CRM bottle. Salinity values can be found [here](https://www.nodc.noaa.gov/ocads/oceans/Dickson_CRM/batches.html). Assume 29.0 for junk sample
5. Open "Titration shiny app" located in the shiny app in the alkalinity_data folder
6. Click "Run app" in the top right of the script window
7. Enter the date of the last calibration from the "pH callibration.csv" file in the Alkalinity_data folder. 
8. Enter the batch number of the titrant used. This should be on the bottle. If you are processing old samples look up the titrant batch you used form the "JPGlab_titranant_info.csv" file
9. If this is a a CRM run, check the CRM box.
10. Click "run"
11. Open the output file for the CRM and check that the error is within 1%. 
12. If not within 1% perform a pH calibration

## Perform calibration
1. Place an empty sample cup at position 0. 
2. Place each buffer in cups and place the cups in positions 1 (pH 7.0), 2 (pH 4.0), and 3 (pH 10.0) of the sample changer. We need 40-60mLs and it can be very inexact. _**The order of the buffers is critical!**_
3. On the LabX main page, click on analysis (bottom left of the screen) and method (top left of screen). Select the calibration method (pH Cal) and click on the green start button at the top of the screen.
4. On the LABX main page, top left - click on the Work Bench to see the sample being measured - this is the same information as is shown on titrator touch screen. 
5. When calibration is completed on the LABX mainscreen open the "DATA" tab and click on results
a. Check the variation in the pH buffers This should be less than 0.3, if it is greater than this repeat with new pH buffers.
6. Click on "Result Sets" > "from the Last 24 hours" (also in the "DATA" tab).
7. Double click the pH calibration results and select the Raw Data tab. Select Print Data Tab then Export To; choose PDF.
a. Save this file in the folder with todays date (yyyymmdd)
8. Open the results details section for the calibration and paste the information with slope and zero point into the "pHCalibration.csv" file in the alkalinity data folder
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/a85e9d2f-11b7-4796-8fb3-fcb08815b4ef)
9. Go to the "measured values" section, record the e values for each pH buffer on the "pHCalibration.csv" file. You might have to click on the arrow to the right to expand the section to choose each result.
10. Record the measured temperature of the buffers during the calibration.


# Run water samples
You can run up to 17 water samples at a time. You should run two replicates from each tank or sample to ensure technical replication.

1. If you have not done a calibration today open the "pHCalibration.csv", update the date to todays date (_yyyymmdd_) and copy the values from the last time the calibration was performed
2. Click on analysis, then method on the LabX main page. Click "TITRATION" and click "Start" then "T5"
3. Enter the number of samples you are analysing (don't forget to add one for the "junk" water)
4. Enter the sample names for each of these samples
5. Add 59-61 g of water sample to clean, dry sample cups and place in sequential positions, recording the mass as you go. <Br>
 - Ensure your water sample was collected at the same time the discrete measurements of salinity (and pH in parametrising carbonate system) were taken (link to dickson?)
6. Once the titration of all samples is completed open the data tab in labX, then Results sets to the left. Select Last 24 hours, and click on the "Titration" run that was just completed and select Export result set > Titration. Then select Export result set > Mass. Data will be exported to the alkalinity_data folder. Click to this folder, then move the two files to the folder with todays date you created earlier (_yyyymmdd_).
7. Create a new salinity file within todays folder (named “Salinity_[todays date].csv”) <br>
a. Create two columns titled “SampleID” and “salinity”<br>
b. Copy the sample names from the "Mass" csv a into the SampleID column <br>
c. Save these files. <br>
8. Open the R script **NAME AN LINK** update the date to todays date and ensure that the titrant batch constants are correct **DETAIL**
9. Run the whole script. An output file called “TA_Output_YYYYMMDD.csv” will be created in today’s folder. Move all these files to a run number folder for todays date  e.g. "Run 1"
10. Discard samples (anything with HgCl or HCl needs to go in the “Hazardous Waste” container underneath the titrator), rinse cups and invert on a drying rack for later use. If a cup had HgCl in it, also discard the first rinse in the “Hazardous Waste” container.
11. Place the HCl drip cup at position 0 to catch any drips from the titrator tube. Lower the sample changer to a sample cup. Store the pH probe based on time until next titrator use.
12. Tun off the titrator.
13. Cap the HCl amber bottle.

# Update data repositories
1. Open github desktop
2. Make sure that the correct repository is selected ("alkalinity_data")
3. Add a comment describing what you did (usually "updated titration") and click the blue "commit to main" button
4. Click on push origin at in the top grey bar

# pH Probe Storage Procedures
•	Temporary (No longer than a week) - can stay in the Rondolino in pH 4.0 Buffer<Br>
•	Medium-term (No longer than a month) - move to the pH probe holder on the titrator, close gray cap<Br>
•	Long-term (Longer than a month) - move to the pH probe holder on the titrator and place clear cap over the end containing KCl, close gray cap<Br>

# Replacing titrant bottles

Update the constants in the R code. Comment out previous constants and add the new ones using the same format.
![image](https://github.com/CraigNorrie/Craigs_Protocols/assets/42049924/4b2b08b2-6f8f-4658-8c61-388ffe0632ae)<Br>
Add the titrant batch info to the "Titrant batch constants" excel sheet located in the alkalinity data folder. 


