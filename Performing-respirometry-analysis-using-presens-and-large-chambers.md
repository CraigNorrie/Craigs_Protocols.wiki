Written by Lindsay Alma--June 2017, updated Feb 2019 <br>
Updated by Craig Norrie 6th July 2023 <br>

Ensure probes have been [calibrated ](https://github.com/CraigNorrie/Craigs_Protocols/wiki/Calibrating-presens-respirometer-sensors)in the last week prior to starting this process. 


## Preparing a water bath
1. Fill a tank with tap or sea water (note: if your water bath is tap water, and your chambers are filled with sea water make sure your salt and fresh water do not mix!)
2. Your tank should be equipped with a chiller and heater, which can be set at the desired temperature and will work with each other in a feedback loop to maintain a consistent temperature (~±0.1°C)
3. The water level should be just below (1-2 cm) the top of the chambers when they are set on the magnetic table
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/bde72e22-4442-4e02-b1ab-5fdf60579029)
4. Make sure your water bath is at the desired temperature before the start of the experiment
5. Do not remove thermistors from the water, and ensure that the electric wires and components are safely away from the water and have a drip loop
6. Don’t use dry ice to chill your water, because it puts the carbonate chemistry out of wack. We learned that the hard way.

## Preparing software for respiration tests
1. Open presens measurement studio 
2. Go to the measurements tab and create a channel for this run by clicking “New: Name this using the format “experimentname_date_runletter” e.g. Juneoysters_07072023_a. (first run of the day is a, second is b and so on.)
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/b749217e-8e4b-4dc4-9cc2-a84e33c04385)
3. Go to the management tab and use the ctrl or shift key to highlight all channels you will be using. 
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/3b1363fa-fb4c-406b-a2f5-006d938afcb1)
4. Using the measurement drop down menu assign these to the measurement that you created in step 2
5. Go to the “Live View” tab—all 8 channels should be highlighted in blue
6. Go to planned end (at the top) and click set. 
7. Set a planned end depending on how long you want your trials to be—press “set” while all active channels are highlighted—this will turn the sensors off at the same time<br>
![image](https://github.com/CraigNorrie/Wiki/assets/42049924/e1e294e9-cbfe-4858-817f-06672877af68)<br>
8. When your water is at the right parameters, all your chambers are loaded with organisms, your sensors are calibrated, magnetic bars are spinning, and sensors are inserted into chambers press “Start” [see the rest of this protocol below to learn how to load your chambers] 

## Prepare a log file to store respirometry information
This will allow the data to be processed using the code in [this repository](https://github.com/CraigNorrie/Respiromerty_code)
1. Create a new spreadsheet with the following information. A template can be [found here](https://github.com/CraigNorrie/Respiromerty_code/blob/main/Resplog_Template_CSV.csv)
> Date<br>
> Time<br>
> Probe (probe/channel number on the respirometer)<br>
> Dry mass<br>
> Run (the run number for that particular date - Start the first run of the day with a, see naming convention in step 2 in previous section)<br>
> Respirometry number (the overall run number for each particular experiment. i.e. the 4th run of a particular experiment will be run 4, even if it is the first one on a particular day)<br>
> Notes<br>
> Any other relevent information for your research question<br>

## Loading the chambers and inserting probes

1. Ensure each chamber does not have any flaws, and the O-ring in the twist top is lightly greased
2. Place both temperature and oxygen probes in the chamber about 2 inches below the top of the chamber, and tightened the gland seal nut
3. Make sure the oxygen probe is in good shape and NEVER bend it or touch the tip, as it will ruin its optical function
4. Place the PreSens box and computer safely outside the line of accidental splashing, and ensure drip loops in all wires
5. Submerge the respiration chamber in a tank with the water you are using for this experiment <br>
             a) Ensure that there are no air bubbles (even small ones) present in or on the chambers

5.	Have your test organisms in a holding tank within reaching distance of your set-up
6.	Place a spinning magnetic bar into the bottom of each chamber lid
7.	Hold the cup part of the chamber upside-down, and place the organism inside
8.	Hold the lid with the spinning rod in the other hand
9.	Submerge both lid and cup with organism into your treatment water
10.	While submerged, Inverse the cup, allowing the organism to fall onto the lid platform, and seal the chamber underwater
11.	Remove the chamber from the water, ensuring there are no air bubbles in the chamber and that the lid is not cross threaded
12.	If there are air bubbles, you may be able to get them out by re-submerging the sealed chamber
13.	Place the chamber on the magnetic table and make sure the magnet is spinning
14.	Ensure that all of the magnetic bars are spinning, to create a current in the chambers, if they are stuck on the sides, gently pick up the chamber and nudge the bar into place (being careful not to create air bubbles while handling the chambers)
15.	Repeat steps 1-12 for all 8 chambers

## Processing the data

Code for processing respirometry data can be [found here](https://github.com/CraigNorrie/Respiromerty_code/tree/main)
