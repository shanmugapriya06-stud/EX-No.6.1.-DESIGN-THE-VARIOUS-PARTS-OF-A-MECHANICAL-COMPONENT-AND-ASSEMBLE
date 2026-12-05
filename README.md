# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 26/11/26

## NAME: SHANMUGAPRIYA R P

## REFERENCE NO: 26009333

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1. Open Autodesk Fusion 360 and create a new design. Set the units to millimetres and save the file with the required name.


2. Component 1 (Base plate): Select the Top Plane and click Create Sketch. Using the Line tool, draw the outline of the plate with the edges of 20, 30, 25 and 20 mm, the slanted edges of 26.47, 26.47 and 20.62 mm, and the stepped cut-out of 14.2 and 27.8 mm. Check that the overall size is 65.29 x 63.41 mm. Apply the Sketch Dimension tool and use the Fillet tool to add the R3 corner

 <img width="557" height="581" alt="image" src="https://github.com/user-attachments/assets/81f2a946-e29c-4eee-9674-400cf598221b" />

3. In the same sketch, use the Center Diameter Circle tool to draw the two Ø6 holes at the upper-left positions and the Ø4 holes at the other marked positions. Draw the 15 mm long slot using the Slot (Center to Center) tool. Position them as shown in the drawing and click Finish Sketch.


4. Click Extrude, select the profile (leaving the holes and slot unselected) and enter 4 mm. In the Operation option, select New Component and click OK.


5. Component 2 (Gear linkage): Select the Top Plane and click Create Sketch. Draw the gear portion as an R15 circle with an R3 hole at its centre. Draw the arm below it, ending in a bottom circle of R5 with an R3 hole, using the Line tool and Tangent constraints. The overall size should be 71.97 mm in length and 31.97 mm in width.


6. Draw the gear teeth on the circumference as shown in detail A (4:1). Sketch one tooth using the dimensions 1, 0.71, 1.54, 2.06 and 0.47 mm, then use the Circular Pattern tool to repeat it around the centre point. Use the Trim tool to remove the unwanted portions and click Finish Sketch.



7. Click Extrude, enter 4 mm, select New Component and click OK. Make the second gear linkage using Ctrl + C and Ctrl + V (or Mirror), since the assembly needs two gears that mesh with each other.

   <img width="311" height="312" alt="Screenshot 2026-12-05 143954" src="https://github.com/user-attachments/assets/1b24351a-ff7a-44ab-a3c2-053b46ade1b5" />

8.: Select the Top Plane and click Create Sketch. Draw two end circles with a centre distance of 45 mm and join them with two tangent lines using the Line tool and the Tangent constraint to form the neck, with a neck length of 36.34 mm. Add a Ø6 hole at the centre of each end circle. The overall length is 55 mm. Click Finish Sketch.


9. Click Extrude, enter 4 mm, select New Component and click OK. Make the second link by copying the component with Ctrl + C and Ctrl + V.


10.Select the Top Plane and click Create Sketch. Draw the finger profile using the Line tool with the long edges of 113 and 74 mm, the notch dimensions of 12, 30 and 4.59 mm, the angles of 44.96 degrees and 154.44 degrees, and the tip dimensions of 7 and 9.9 mm. Draw the bottom end with R6 and two R3 holes placed 25 mm apart. The overall size is 149.84 x 58.99 mm. Use the Fillet tool for the R3 corners and click Finish Sketch. 

11. Click Extrude, enter 10 mm, select New Component and click OK. Make the second finger by copying it, or by using the Mirror tool for the opposite hand.


12. Assembly: Go to the Assemble menu and click Joint. Pick the hole centres or faces to be connected and set the joint type to Revolute for the gear linkages on the base plate, the links on the gear arms and the fingers, and the fingers on the base plate. Use the Rigid type only for parts that should not move. Then use the Motion Link option or drag the arm to check that the two gears mesh properly.

    
<img width="717" height="385" alt="image" src="https://github.com/user-attachments/assets/7568404d-13e0-4a60-9778-77cd16af1c0e" />

13. Check that all the parts move correctly and that there is no interference or overlapping between them.


14. After checking, switch to the Drawing workspace and create the drawing in ISO standard format. Add the front, side and isometric views with the dimensions and the parts list (Item, Qty, Part Number, Material: Steel). Verify the final views and save the drawing.


## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:

<img width="1282" height="671" alt="Screenshot 2026-12-05 235948" src="https://github.com/user-attachments/assets/d98fbd9f-0b04-4df8-a7d3-4a07467ccc4a" />

## DRAWING:

<img width="1272" height="742" alt="image" src="https://github.com/user-attachments/assets/9c767fa1-7e38-4327-9e4c-e5f41382f64a" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
