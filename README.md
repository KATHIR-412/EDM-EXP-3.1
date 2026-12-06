# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 02/11/2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Create the sketch of the top-view profile
Open a new design and click Create Sketch, then select the XY (top) plane. Use the Line tool (L) to draw the U-shaped outline of the top view. Type the dimensions in the boxes while drawing: 52 mm overall length and 11 mm prong width.
<img width="403" height="298" alt="Screenshot 2026-12-04 151643" src="https://github.com/user-attachments/assets/6f6028d1-0008-4f1c-beb1-363b15194be9" />

## Step 2: Dimension the sketch
Use Sketch Dimension (D) to define the profile: 52 mm overall length, 40 mm overall width, both prongs 11 mm wide, and slot depth 41 mm. This leaves an 18 mm wide slot and an 11 mm wall at the closed end.
<img width="410" height="316" alt="Screenshot 2026-12-04 151657" src="https://github.com/user-attachments/assets/6fc2d81d-f715-4030-8247-a6a79b3320af" />


## Step 3: Extrude the profile
Click Finish Sketch, press E (Extrude), and select the profile. Set Direction to One Side, enter a Distance of 32 mm, set Operation to New Body, and click OK.

<img width="490" height="303" alt="Screenshot 2026-12-04 151706" src="https://github.com/user-attachments/assets/40c65466-cc33-4f5f-b483-61c3c24c8b7a" />

## Step 4: Add the shank
Select the flat end face of the closed end and click Create Sketch. Draw a Center Diameter Circle of Ø18 mm at the centre of the face. Click Finish Sketch, press E, and extrude 32 mm with Operation set to Join.
<img width="560" height="320" alt="Screenshot 2026-12-04 151716" src="https://github.com/user-attachments/assets/c61754bf-5524-4f1c-b4bc-31b2d5091baa" />


## Step 5: Cut the pin hole
Select the side face of a prong and click Create Sketch. Draw a Center Diameter Circle of Ø16 mm, positioned 16 mm from the open end and 16 mm from the bottom edge. Click Finish Sketch, press E, and extrude with Operation set to Cut and Extent set to All, so the hole passes through both prongs.

<img width="567" height="289" alt="Screenshot 2026-12-04 151725" src="https://github.com/user-attachments/assets/9c6411c8-4150-4abf-b0f8-9d7a8719743f" />

## Step 6: Round the open end with a fillet
Go to Modify > Fillet (F) and select the four edges at the top and bottom of the open ends of the two prongs. Enter a radius of 16 mm and click OK. The ends become rounded and concentric with the Ø16 hole.

<img width="550" height="248" alt="Screenshot 2026-12-04 151733" src="https://github.com/user-attachments/assets/48dacdc1-b49f-4f0f-8ba0-fab0424397e9" />

## Step 7: Create the drawing sheet
After finishing the model, click Design > Drawing > From Design. Set Standard to ISO, Units to mm, and Sheet Size to A3 (landscape). Then place the views and add the dimensions.
## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)

## OUTPUT:
<img width="700" height="500" alt="Screenshot 2026-12-04 151820" src="https://github.com/user-attachments/assets/0abb054b-d872-4828-b9c5-d2320b0c0bd8" />

## RESULT:
Thus, 3D model is created from orthographic projection .
