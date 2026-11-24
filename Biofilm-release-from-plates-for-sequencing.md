Protocol for releasing biofilm communities from shell fragments for DNA extraction

Method developed with input from Kyle Asfahl.

# Required materials
* 10X PBS (Fisher BP399-500, filter-sterilised and DNase-free)
* Tween 80
* DTT, molecular biology grade (Thermo R0861)
* Autoclaved nanopure water
* 1 L media bottle (autoclaved)
* 0.22 µm PES syringe filters and Luer-lock syringes
* Sterile razor blades
* Sterile sample (specimen) cups
* Sterile 15 mL and 50 mL conical tubes, 1.5 mL microcentrifuge tubes
* Vortex
* Qiagen DNeasy PowerSoil Pro kit

# Stock solutions
_**All nanopure water used in this protocol must be autoclaved before use.**_

## 1X PBS + 0.1% Tween 80 (1 L)
1. In an autoclaved 1 L media bottle, combine 100 mL 10X PBS and 900 mL autoclaved nanopure water. If the 10X PBS has crystals, warm to room temperature and swirl until clear first.
2. Add 1 mL of Tween 80 straight into the PBS through a 0.22 µm syringe filter. Tween is very viscous, so push it through slowly.
 - _**Tween cannot be autoclaved**_, which is why it is filter-sterilised into the bottle.
3. Invert gently to mix without foaming. The Tween often clumps in the bottle - place the bottle in a tub of hot water until the clumps dissolve.
4. Label "1X PBS + 0.1% Tween 80" with the date and store at 4 °C.
 - _**Do not add DTT to the bulk bottle**_ unless you will use it all that day.

## 1 M DTT stock (10 mL)
_**Wear gloves**_ - DTT is an irritant.
1. Weigh 1.54 g DTT into a sterile 15 mL tube.
2. Add ~8 mL autoclaved nanopure water and invert until dissolved, then bring to 10 mL.
3. Filter-sterilise the solution through a 0.22 µm syringe filter into a fresh sterile tube.
 - _**This step is essential**_ - the DTT powder is not sterile, and DTT cannot be autoclaved.
4. Aliquot into sterile microcentrifuge tubes (100 µL aliquots = one sample; 350 µL = a 50 mL batch). Label "1 M DTT, filter-sterilised" with the date and store at -20 °C.
 - Thaw one aliquot per use and discard leftovers. Do not refreeze - DTT oxidises in solution.
 - 10 mL of stock makes ~1.5 L of release buffer (~100 samples at 15 mL each).

# Release buffer (RB)
Final composition: 1X PBS pH 7.4, 0.1% Tween 80, 6.5 mM DTT. Make fresh on the day of use - DTT loses activity once diluted. Each sample uses **15 mL RB** (10 mL to rinse the Whirl-Pak + 5 mL added to the cup).

| Volume | PBS + Tween | 1 M DTT (add last) |
|---|---|---|
| 1 sample (15 mL) | 15 mL | 97.5 µL |
| 10 samples (200 mL) | 200 mL | 1.3 mL |
| 15 samples (250 mL) | 248.4 mL | 1.625 mL |
| 300 mL | 300 mL | 1.95 mL |
| 1 L | 1 L | 6.5 mL |

Rule of thumb: **65 µL of 1 M DTT per 10 mL** of PBS + Tween.

Mix gently by inversion (~10 times) and label "RB: 1X PBS, 0.1% Tween 80, 6.5 mM DTT" with the date.

# Releasing the biofilm community
1. Make the release buffer (see above).
2. Remove the shell sample from the Whirl-Pak. Using a sterile razor blade, scrape as much biofilm as possible into a sterile sample cup, then place the shell itself in the cup. <Br>
 - Scraping removes much more biofilm than agitation alone (left: shaking only; right: shaking and scraping). <Br>
<img width="400" alt="Shell fragments after shaking only vs shaking and scraping" src="https://github.com/user-attachments/assets/e67c1798-f8a4-44a4-a28e-9f888d06f2b8" />

3. Add 10 mL of release buffer to the Whirl-Pak to rinse out any remaining material, then tip this into the sample cup.
4. Add 5 mL of release buffer directly to the sample cup.
5. Pulse vortex for 1 minute.
6. Let sit at room temperature for 10 minutes.
7. Pulse vortex for 1 minute.
8. Let sit at room temperature for another 10 minutes.
9. Move all material and liquid to a sterile 15 mL conical tube.
10. Centrifuge for 10 minutes at 4,000 rpm. <Br>
<img width="400" alt="Pellets in 15 mL tubes after centrifuging" src="https://github.com/user-attachments/assets/f766ed8b-4a23-4a5c-94be-cec9785e053a" />

11. Aspirate off the supernatant.
12. Transfer the pellet to a 1.5 mL tube. <Br>
<img width="300" alt="Pellets transferred to 1.5 mL tubes" src="https://github.com/user-attachments/assets/6864170f-e92f-43f3-96bd-f6a9d3d9147a" />

_**UNRESOLVED - needs work for the next project:**_ The pellet at the bottom of the 15 mL conical tube cannot be reached or drawn up with a pipette, so transferring it to a 1.5 mL tube (step 12) is a problem. Constraints: the pellet should only be resuspended in RB or PBS, and new equipment is undesirable because of the risk to sterility.

Suggestions to test (none have been trialled yet):
 - **Do the final spins in the 1.5/2 mL tube.** After spinning in the 15 mL tube, pour off the supernatant leaving ~1 mL. Vortex to resuspend the pellet in that 1 mL, then load it into a 2 mL tube a bit at a time, spinning and discarding the supernatant between loads. The pellet forms in the tube that goes into extraction, so no transfer of the pellet is needed. Downside: extra spins.
 - **Vortex and pour.** Leave a small volume of PBS, vortex hard to break up the pellet and pour it into the 1.5 mL tube rather than pipetting. Rinse with a little more PBS and pour that in too. Messy, but avoids the pipette.
 - **Remove grit first.** If the pellet won't go up a pipette because it contains shell fragments or mucus, do a short low-speed spin (~1 min) to drop the grit, move the cloudy supernatant to a fresh tube, then spin hard for a softer, mostly-cell pellet. Risk: losing cells still attached to the grit, so compare a few samples both ways first.

# DNA extraction
DNA is extracted from the released community using the Qiagen DNeasy PowerSoil Pro kit. Follow the [Qiagen Powersoil pro Mim_C protocol](Qiagen-Powersoil-pro-Mim_C-protocol), adding the pellet as the sample at step 2.