# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:07/12/2026

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
step1:Launch Software & Set Active Units: Open Autodesk Fusion 360 and create a new design (Ctrl + N). In the left-side Browser panel, expand Document Settings, click Change Active Units, verify that the active unit is set to Millimeter (mm), and click OK. Save the file as Ex_2_2_3D_Model.

step2:Create a New Sketch on the Base Plane: Click on the Create Sketch icon under the SOLID > CREATE menu and select the horizontal XY Plane (Top plane) as the sketching plane.

step3:Sketch the Base Plate Profile: Select the Center Rectangle (or 2-Point Rectangle) tool from the SKETCH > CREATE menu. Click the origin (0,0) and draw a rectangle with a length of 92 mm and a width of 42 mm. Ensure all four lines turn black, confirming the sketch is fully constrained.

![image](https://user-images.githubusercontent.com/113594316/198825274-c6a8d3ee-fb19-4641-b915-8d2e000c40a8.png)

step4:Finalize Base Sketch & Extrude Base Plate: Click Finish Sketch on the top toolbar. Select the Extrude (E) option under SOLID > CREATE, click inside the 92 mm × 42 mm rectangular profile, enter a distance of 10 mm upwards, set Operation to New Body, and click OK.

![image](https://user-images.githubusercontent.com/113594316/198825282-0d3de4b8-b6d9-446a-ae2a-461955057399.png)

step5:Sketch the Rear Vertical Wall: Click Create Sketch and select the top flat face of the 10 mm base plate. Select the 2-Point Rectangle (R) tool, start from the back-left corner, and draw a rectangle along the back edge spanning the full 92 mm length with a thickness of 10 mm. Click Finish Sketch.

![image](https://user-images.githubusercontent.com/113594316/198825301-194365b4-69d2-42ad-8545-a68d3ca1f442.png)

step6:Extrude the Rear Vertical Wall: Press E (Extrude), select the 92 mm × 10 mm rear strip profile, set the distance to 46 mm upwards (so that the total height from the bottom face equals $10 + 46 = 56\text{ mm}$), set Operation to Join, and click OK.

![image](https://user-images.githubusercontent.com/113594316/198825314-b90f6aba-da26-4f0d-8d61-a03e8ad0d765.png)

step7:Sketch the Top Horizontal Overhang: Click Create Sketch and select the top horizontal face (92 mm × 10 mm) of the rear vertical wall. Using 2-Point Rectangle (R), start from the back-left corner and draw a rectangle extending forward to a total depth of 40 mm and full length of 92 mm. Click Finish Sketch.

![image](https://user-images.githubusercontent.com/113594316/198825328-205fac21-1322-4d67-894b-6fd92e454e26.png)

step8:Extrude the Top Horizontal Overhang: Activate Extrude (E), select the 92 mm × 40 mm rectangular profile, enter a distance of -10 mm (downwards), set Operation to Join, and click OK.

step9:Sketch the Top Semi-Circular Slot (Ø16 mm): Click Create Sketch on the topmost horizontal face (92 mm × 40 mm). Select Center Diameter Circle (C), locate the exact midpoint of the front edge (46 mm from either side), and draw a circle of diameter 16 mm (Ø16). Click Finish Sketch.

step10:Cut the Top Semi-Circular Slot: Select Extrude (E), choose only the semi-circular profile inside the top overhang, extrude by -10 mm downwards through the plate with Operation set to Cut, and click OK.

step11:Create a Central Construction Plane for the Rib: Go to CONSTRUCT > Midplane, select the left outer vertical face and the right outer vertical face (92 mm apart) to generate a central reference plane at 46 mm, and click OK.

step12:Sketch the Central Triangular Rib: Click Create Sketch on the newly created Midplane. Use Project (P) to reference the inner edges, then use the Line (L) tool to draw a closed right-angled triangle connecting the inner base-wall corner, forward 32 mm along the top of the base plate to the front edge (42 mm total width), and upward 36 mm along the rear wall to the underside of the top overhang. Click Finish Sketch.

step13:Extrude the Central Rib Symmetrically: Press E (Extrude), select the triangular rib profile, set Direction to Symmetric, Measurement to Whole Length, enter a thickness of 10 mm (5 mm on each side), set Operation to Join, and click OK.

step14:Sketch the Two Base Mounting Holes (Ø20 mm): Click Create Sketch on the top horizontal face of the base plate. Draw two Center Diameter Circles (C) of diameter 20 mm (Ø20)—one on the left side and one on the right side of the central rib. Use Sketch Dimension (D) (or Mirror) to position both holes symmetrically on the base plate. Click Finish Sketch.

step15:Cut the Base Mounting Holes: Select Extrude (E), click both Ø20 mm circular profiles simultaneously, set the distance to -10 mm downwards (all the way through the base plate), set Operation to Cut, and click OK.

step16:Inspect & Verify the 3D Model: Use the Inspect > Measure (I) feature to verify all critical dimensions (92 mm length, 42 mm base width, 56 mm total height, 40 mm top overhang, Ø16 mm slot, and 2 × Ø20 mm holes) and save the completed 3D solid model (Ctrl + S).

![image](https://user-images.githubusercontent.com/113594316/198825337-455049de-f053-48b8-9dd0-ebeb189c0dde.png)

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198825351-b514a4e7-06af-4ee0-8197-e8267749f8a8.png)

## OUTPUT:
<img width="1536" height="1024" alt="4 1 ex" src="https://github.com/user-attachments/assets/19e94e53-da43-4669-b387-0f2782f540d3" />

## RESULT:

Thus, the cut section for solid model is created.

