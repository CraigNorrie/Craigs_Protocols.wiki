Protocol to use the Mettler Toledo T5 titrator in UW Padilla Gamino Lab

# Daily startup procedures 
## Check reagents
1. Check that tripour of water is full of DI water (from room 186, black hose to left of sink)
2. Check the volume of HCl in the amber bottle. You will need at least 50mL to process a single sample (30mL for initial purging procedure and ~5mL for each subsequent sample).
3. Swirl the HCL amber bottle to mix the acid with any droplets that may have condensed onto the glass.
4. Check the hose in the HCL amber bottle to ensure it reaches the bottom of the bottle.
5. Uncap the HCL bottle. Remember to re-cap it at the end of the day!! <Br>
6. Create a folder with todays date in the alkalinity folder (_yyyymmdd_)

_**IMPORTANT**_: Replacement HCl bottles are stored **[TODO: LOCATION]**. If the volume of HCl is below the halfway mark, please submit a purchase request for more acid, as there is significant lead time for receiving new orders of HCl. When you open a new bottle, follow [Replacing titrant bottles](#replacing-titrant-bottles).

## Start LabX Software, Titrator, and Rondolino
1. Turn the titrator on (button on front of cube). <Br>
      a. If the titrator won’t connect to the computer (you get the “connecting to LabX” screen for a long time), restart the computer
2. Open LabX.
3. Turn the Rondolino on (switch on rear, lower right). It will perform a brief system check, where the probes will raise, and the carousel will rotate, before returning the probes and carousel to their original positions.
4. Press “ok” on the touchscreen module for every probe/instrument detected.

## Sample changer positions
Each cup goes in the hole to the **left** of its number label on the sample changer (e.g. the cup for position 1 goes in the hole to the left of the "1"). The titrator starts sampling at position 1 and works through the positions in order.

## Prepare the Titrator by Removing All Bubbles From Tubing
Any bubbles in the red tubing must be removed to ensure accurate volume measurements during titrations.
1. Add cups to positions 1 and 2, then on LabX start the method titled BURETTE RINSE. This will do three cycles of pushing HCl through the titrator (or, on the titrator touchscreen, select Manual > Burette Rinse, accept the defaults and push START). While it runs, check all the red tubing for bubbles (shine a cellphone flashlight behind the tubing) and flick or lightly tap any areas with bubbles to help expel them.
2. At the end of the cycle, the cup in position 1 should have pure HCl and the cup in position 2 should have pure DI water. 
3. Make sure the titrator head is in the **rotate** position, then press Manual > Sample Changer > Move to position > 1 on the touchscreen to raise the sample changer head. Dump the HCl back into the bottle. Wipe down the titration head with a kimwipe (this is important to get water off it before it starts filling another HCl cup).
4. Repeat steps 1-3 until all bubbles are purged.
5. Rinse the acid cup with DI water and leave inverted on drying rack above sink when finished.

# Measure CRMs (CO2 Reference Materials) and Calibrate the pH probe if necessary - Do this once a week at least

## Measure CRMs
This is to ensure precision of the titrations <Br>
_**CAUTION:**_ CRMs are poisoned with mercury (II) chloride (<1%) and should be handled with care! Wear gloves. No food and drink in lab

1. Open LabX. Under the methods tab, single-click “Titration” and click “Start task” at the top of the screen. Select T5 (our titrator)
2. Carefully open the small gray cap on the pH probe, add KCl if needed; the liquid inside the pH probe should be within or above the frosted glass portion.
3. Insert the probe behind the Temperature Sensor and either across from, or in front of the acid line. _The stirrer stirs clockwise, so in order to get accurate readings, the acid line should not be directly behind the pH probe_.
4. Enter the number of samples you wish to run (3 samples – 1 junk and 2 CRMs).
5. Take the sample cups ‘Junk Seawater’, ‘CRM 1’, and ‘CRM 2’ and a serological pipette and pipettor to the scale
6. Type the sample names into the spaces in labx (“JUNK”, “CRM1”, and “CRM2”).
7. Add between 59-61 g of seawater into the ‘Junk Seawater’ cup. This is a backup in case any bubbles were missed during titrator preparation. Record the mass. This does not need to be perfectly accurate
8. For each sample, record the batch number of the CRM. Carefully pipette between 59-61 g of CRM into each CRM cup. Record the masses in LabX. In hot weather try and do this relatively quickly to avoid evaporation impacting the weights. 
9. Keep the empty CRM bottles, along with their bands and clips. They go in the grey crates in the spec room.
10. Place the ‘Junk Seawater’ sample in position 1, and ‘CRM 1’ and ‘CRM 2’ in positions 2 and 3 respectively (see [Sample changer positions](#sample-changer-positions)).
11. Click ok on the task editor to start the titration

## Process the CRM results
1. Once titration has completed open the data tab, then Results sets to the left. Select Last 24 hours, and click on the "Titration" run that was just completed and select Export result set > Titration. Then select Export result set > Mass. Data will be exported to the alkalinity_data folder. Click to this folder, then move the two files to the folder with todays date you created earlier (_yyyymmdd_).
2. Dispose of the CRM samples in the toxic waste container. Rinse with DI water and discard into the toxic waste container again to ensure no mercuric acid goes down the drain.
3. Open the CRAIGCULATOR app using the desktop shortcut (the app is in the `Titration_shiny_app` folder in alkalinity_data). See the README in that folder for full details and troubleshooting.
4. On the **Calculate TA** tab: <br>
a. Enter today's date (_yyyymmdd_) <br>
b. Select the titrant batch number from the dropdown. This is printed on the HCl bottle. <br>
c. Tick **CRM run?** and enter the CRM batch number (the number only, e.g. `195`). You do **not** need a salinity file for CRM runs - salinity and alkalinity for the batch are pulled from the [Dickson CRM website](https://www.ncei.noaa.gov/access/ocean-carbon-acidification-data-system/oceans/Dickson_CRM/batches.html) (the computer needs to be online). <br>
d. Click **Run**. The app uses the most recent calibration in "pHCalibration.csv" automatically.
5. Open "_yyyymmdd_\_CRM_TA.csv" in today's folder and check the `CRMerror_pct` column. Ignore the junk sample, which will show a large error.
6. An error within ±2% is acceptable. **Only perform a pH calibration if the error of either CRM is above 2%**, then re-measure the CRMs.
7. If all good, create a folder within todays date titled CRM and place all the CRM data into this folder

_**IMPORTANT**_: If CRM is running low, please submit a purchase request for more, as there is significant lead time for receiving new orders.

## Alternative: process the results with the R script
Use this only if the app is unavailable. The app is the preferred method.
1. Export the Titration and Mass files from LabX and move them into today's folder (step 1 above). The titration file must keep its LabX name, "Silbiger TA (EP)r1_yyyymmdd_.csv".
2. Make sure today's calibration is in "pHCalibration.csv". If you performed a calibration through the app's **Perform calibration** tab, this is already done. If not (e.g. the app is unavailable), add it manually - see [Manually adding a calibration](#manually-adding-a-calibration). You do **not** need to copy the previous calibration forward; the most recent complete calibration is used.
3. Create a salinity file in today's folder (named “Salinity_[todays date].csv”) with columns “SampleID” and “salinity”, with sample names in the same order as the "Mass" csv. For CRMs, use the salinity for the batch from the [Dickson CRM website](https://www.ncei.noaa.gov/access/ocean-carbon-acidification-data-system/oceans/Dickson_CRM/batches.html). Use 29.0 for the junk sample.
4. Open the R script **[TODO: SCRIPT NAME AND LINK]**, update the date to today's date and set the titrant batch number. Titrant constants (C1–C4) are read from "JPGlab_titranant_info.csv" in the alkalinity_data folder.
5. Run the whole script. Calculate CRM error as (measured CRM alkalinity - batch alkalinity)/batch alkalinity*100, using the batch alkalinity from the Dickson website.
6. An error within ±2% is acceptable. Only perform a pH calibration if the error of either CRM is above 2%.

## Perform calibration
Only needed if the CRM error is above 2% (see above).
1. Place an empty sample cup at position 0. 
2. Place each buffer in cups and place the cups in positions 1 (pH 7.0), 2 (pH 4.0), and 3 (pH 10.0) of the sample changer. We need 40-60mLs and it can be very inexact. _**The order of the buffers is critical!**_
3. On the LabX main page, click on analysis (bottom left of the screen) and method (top left of screen). Select the calibration method (pH Cal) and click on the green start button at the top of the screen.
4. On the LABX main page, top left - click on the Work Bench to see the sample being measured - this is the same information as is shown on titrator touch screen. 
5. When calibration is completed on the LABX mainscreen open the "DATA" tab and click on results<br>
a. Check the variation in the pH buffers This should be less than 0.3, if it is greater than this repeat with new pH buffers.
6. Click on "Result Sets" > "from the Last 24 hours" (also in the "DATA" tab).
7. Double click the pH calibration results and select the Raw Data tab. Select Print Data Tab then Export To; choose PDF.<br>
a. Save this file in the folder with todays date (yyyymmdd)
8. Open the CRAIGCULATOR app and go to the **Perform calibration** tab. The date fills in as today; change it only if you are entering an older calibration.
9. From the results details section of the calibration in LabX, enter the **zero point** and **slope** into the app.
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/a85e9d2f-11b7-4796-8fb3-fcb08815b4ef)
10. Go to the "measured values" section in LabX and enter the mV (E) value and measured temperature for each pH buffer (4, 7 and 10) into the app. You might have to click on the arrow to the right to expand the section to choose each result.
11. Check the plot and summary in the app - R² should be close to 1.
12. Click **Save calibration**. This writes to "pHCalibration.csv" (make sure the file is not open in Excel) and is used automatically from the next TA run onward.

### Manually adding a calibration
Use this if the app is unavailable or you are processing with the R script.
1. Close the app, then open "pHCalibration.csv" in the alkalinity_data folder.
2. Add a new row at the bottom with the date of the calibration (_yyyymmdd_).
3. From the results details section of the calibration in LabX, enter the slope and zero point in their columns.
4. From the "measured values" section, enter the mV (E) value for each buffer in the pH4, pH7 and pH10 columns, and the measured temperature of each buffer in its column.
5. Keep the existing column headers and order. The pH4, pH7 and pH10 mV values must all be filled in: rows missing any of these are skipped, and the previous complete calibration is used instead.
6. Save and close the file.


# Run water samples
You can run up to 17 water samples at a time. You should run two replicates from each tank or sample to ensure technical replication.

1. Click on analysis, then method on the LabX main page. Click "TITRATION" and click "Start" then "T5"
2. Enter the number of samples you are analysing (don't forget to add one for the "junk" water)
3. Enter the sample names for each of these samples
4. Add 59-61 g of water sample to clean, dry sample cups and place in sequential positions starting at position 1 (see [Sample changer positions](#sample-changer-positions)), recording the mass as you go. <Br>
 - Ensure your water sample was collected at the same time the discrete measurements of salinity (and pH in parametrising carbonate system) were taken (link to dickson?)
5. Once the titration of all samples is completed open the data tab in labX, then Results sets to the left. Select Last 24 hours, and click on the "Titration" run that was just completed and select Export result set > Titration. Then select Export result set > Mass. Data will be exported to the alkalinity_data folder. Click to this folder, then move the two files to the folder with todays date you created earlier (_yyyymmdd_).
6. Create a new salinity file within todays folder (named “Salinity_[todays date].csv”) <br>
a. Create two columns titled “SampleID” and “salinity”<br>
b. Copy the sample names from the "Mass" csv into the SampleID column, **in the same order** (the app matches samples by row order, so a misordered file gives wrong TA values with no error) <br>
c. Enter the salinity for each sample. Use 29.0 for the junk sample. <br>
d. Save the file. <br>
7. Open the CRAIGCULATOR app using the desktop shortcut. On the **Calculate TA** tab enter today's date, select the titrant batch number from the dropdown (if you are processing old samples, look up the batch you used in "JPGlab_titranant_info.csv"), leave **CRM run?** unticked and click **Run**.
8. An output file called "_yyyymmdd_TA_final.csv" will be created in today’s folder. Move all these files to a run number folder for todays date  e.g. "Run 1"
9. Discard samples (anything with HgCl or HCl needs to go in the “Hazardous Waste” container underneath the titrator), rinse cups and invert on a drying rack for later use. If a cup had HgCl in it, also discard the first rinse in the “Hazardous Waste” container.
10. Place the HCl drip cup at position 0 to catch any drips from the titrator tube. Lower the sample changer to a sample cup. Store the pH probe based on time until next titrator use.
11. Turn off the titrator.
12. Cap the HCl amber bottle.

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

When you open a new bottle, add its batch to the CRAIGCULATOR app:
1. Open the app and go to the **New titrant batch** tab.
2. Enter the **batch number** and the **date opened**.
3. Enter **C1–C4** from the certificate of analysis. The picture in the app shows where each value is on the certificate.
4. Click **Add batch**. This writes to "JPGlab_titranant_info.csv" (make sure the file is not open in Excel). The app will refuse duplicate batch numbers or missing constants. You no longer need to edit the R code or the csv by hand.