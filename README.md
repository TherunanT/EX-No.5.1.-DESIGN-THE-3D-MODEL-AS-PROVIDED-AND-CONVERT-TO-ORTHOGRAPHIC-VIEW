# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE: 11-11-2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### Step-1: Start Sketch command and Select the Plane  
1. Open Autodesk Fusion 360.
2. Create a new design file.
3. Click on Create Sketch.

<img width="296" height="370" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/75a5f221-3c83-4f85-beed-0a484c4c779a" />

4. Select the Top(XY) Plane.
### Step-2: Create the Slot  
1. Select the Slot  > Center to Center Slot  tool from the Sketch toolbar.
2. Draw the slot with the distance between the points as 100mm.
3. Set the slot diameter to 76mm.
4. Select Circle > Center Diameter Circle.
5. Draw two circles of diameter 24mm with the two points on the slot as center.
6. Click Finish Sketch.
	
<img width="261" height="326" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/ca2cf229-34fe-4daa-8291-126d5a1654ec" />
	  
### Step-3: Extrude the Slot 
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch of the region between the slot and the circles  .
3. Enter the extrusion distance as 15mm.
4. Press Enter to complete the extrusion.

 <img width="454" height="806" alt="Screenshot      (82)" src="https://github.com/user-attachments/assets/543063e3-05fe-4419-ba00-78123b35fd88" />

### Step-4: Create a New Sketch
1. Select Create Sketch from the toolbar to begin another sketch.
2. Select the top surface of the slot as the sketch plane.
### Step-5: Create the Central raised Portion
1. Select Circle > Center Diameter Circle.
2. Draw a circle of diameter 55mm at the center.
3. Draw two circles of diameter 24mm with the two points on the slot as center.
4. Draw the concentric circle inside those two circles of diameter 12mm.
5. Draw lines using line tool and tangent those lines to circles of diameters 55mm and 24mm using tangent tool.
6. Using a trim tool, trim the unnecessary parts.
7. Click finish sketch.
8. Extrude the sketch to a distance 40mm using the Extrude tool.
9. Again select the Extrude tool, change the operation to cut and select the two 12mm diameter circles from the sketch, set cut distance to 30mm  and press enter.

<img width="410" height="513" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/9e0156de-66bb-4b78-80cb-d546e0a816d4" />
          
### Step-6: Create the side portion
1. Create a new sketch and Select the front plane.
2. Draw a slanting line connecting the top of the Central raised Portion and the top of the base portion.
3. Click Finish Sketch.
4. Using the Extrude tool select the operation to symmetric distance ,select the sketch and extrude it to a distance of 4mm and press enter.
### Step-7: Create the Central Circular Portion
1. Create a new sketch and Select the top surface of the central raised portion.
2. Draw concentric circles using the Center Diameter Circle tool.
3. Set the required diameters as 46 mm, 40 mm, 20 mm and 10 mm, according to the sectional drawing.
4. Click Finish Sketch to complete the circular profiles.
5. Using the Extrude tool select the sketch and extrude it to a distance of 10mm.
### Step-8: Create the base raised portion 
1. Click Create sketch and select the bottom surface of the profile.
2. Select Circle > Center Diameter Circle.
3. Draw a circle of diameter 55mm at the center.
4. Draw two circles of diameter 20 mm which are 90mm away from each other.
5. Draw the concentric circle inside those two circles of diameter 10mm.
6. Draw lines using line tool and tangent those lines to circles of diameters 55mm and 20mm using tangent tool.
7. Using a trim tool, trim the unnecessary parts.
8. Click finish sketch.
9. Extrude the sketch to a distance 25mm using the Extrude tool.
10. Again select the Extrude tool, change the operation to cut and select the two 10mm diameter circles from the sketch ,drag  throughout the sketch and press enter.
11. Click Create Sketch and select the button surface.
12. Click Create > Rectangle > Center Rectangle.
13. Then create a rectangle of dimensions having length 110mm and width 55mm.
14. Place the rectangle.
15. Click finish sketch.
16. Select the Extrude tool, change the operation to cut and select the rectangle, give extrude distance as 3mm and press  enter.

<img width="454" height="806" alt="Screenshot      (82)" src="https://github.com/user-attachments/assets/25d635cc-4b45-429e-8e33-9014edfd8160" />


### Step-9:  Create the Central Circular Openings 
1. Select the top face of the central circular portion and create a new sketch.
2. Draw a circle of radius 40mm using the Center Diameter Circle tool.
3. Click Finish Sketch.
4. Select the Extrude tool, change the operation to cut and select the circle from the sketch, drag  throughout the sketch and press enter.
5. Select the Chamfer command from the Solid toolbar.
6. Select Equal distance chamfer
7. Click on the edge of the inner circle needed to chamfer.
8. Drag the arrow up to the required distance.
9. Press Enter to apply the chamfer.
### Step-10: Create a new Offset Plane
1. Click Construct > Offset plane from the solid toolbar.
2. Then select the bottom plane.
3. Set the offset distance to 30mm.
4. Press Enter.

<img width="374" height="665" alt="Screenshot      (83)" src="https://github.com/user-attachments/assets/3210dfa1-bea3-4fb8-8a59-d57823b4fcb3" />
	

### Step-11: Sketch on the new Offset Plane
1. Click Create Sketch and Select the newly created offset plane.
2. Select Circle > Center Diameter Circle.
3. Draw a circle of diameter 20mm at the center.
4. Draw the concentric circle inside those two circles of diameter 10mm.
5. Click Finish Sketch.
6. Select the Extrude tool and select the region between 20mm and 10mm diameter circle, give the extrude distance as 20mm and press  enter.
7. Click Create Sketch and select the offset plane.
8. Draw two parallel lines connecting the circles of diameter 20mm and 40mm having distance 5mm between them.
9. Click the circular pattern tool and select the lines and give pattern 4 and press enter.
10. Extrude the sketch to a distance of 15mm using the Extrude tool.
### Step-12: Fillet
1. Click the Fillet from the solid toolbar.
2. Select the edges of the profile that need to be filleted.
3. Type the fillet radius as 2 mm and press enter.


## OUTPUT

<img width="1018" height="727" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/9a0d5ea0-96ed-4083-ae08-a1039c84a566" />

<img width="937" height="670" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/8d6cfeba-5137-483e-9ecf-aba4b9f729ba" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


