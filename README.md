# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
## PROCEDURE:

Step 1. Start Autodesk Fusion 360, create a new part design and set the document units to mm.

Step 2. Click Create Sketch and choose the XZ plane (front view) to draw the front profile of the component.

Step 3. Choose Create → Circle → Center Diameter Circle and draw a circle of Ø220 mm (R110 mm) with its centre at the origin.

<img width="587" height="280" alt="Step 3" src="https://github.com/user-attachments/assets/db1f50fd-86b6-4c76-9272-d036f626a827" />

Step 4. Choose Create → Rectangle → Center Rectangle and draw a 120 mm × 120 mm rectangle centred about the origin. Then use Trim to remove all the parts lying below the X-axis.

<img width="286" height="286" alt="Step 4a" src="https://github.com/user-attachments/assets/e23d020b-f37d-4d57-9618-18f6bc2b3274" />

<img width="470" height="256" alt="Step 4b" src="https://github.com/user-attachments/assets/df7d7706-fd71-4c37-a605-a59da329f610" />

<img width="527" height="380" alt="Step 4c" src="https://github.com/user-attachments/assets/2b266d24-1b68-48b5-affe-d497cf17af71" />

Step 5. Click Finish Sketch and choose Create → Extrude. Select the combined semicircular profile and extrude it in the symmetric direction by 75 mm. Click OK to form the main plate.

<img width="332" height="237" alt="Step 5a" src="https://github.com/user-attachments/assets/6383a548-1364-4c6b-bf14-52e3cedc77fc" />

<img width="497" height="266" alt="Step 5b" src="https://github.com/user-attachments/assets/ba2a3a10-b183-4c91-9b83-127bd1b4cca4" />

Step 6. Select the XY plane and create an offset construction plane 110 mm above the base datum. Click Create Sketch on this plane and draw a Ø20 mm circle at the centre of the arched portion.

Step 7. Click Finish Sketch, choose Create → Extrude, select the circular profile, set the operation to Cut and the extent to Through All, then click OK to make the central Ø20 mm hole.

<img width="525" height="486" alt="Step 7" src="https://github.com/user-attachments/assets/9015e776-7f59-4206-8d9b-11232e0b45fc" />

Step 8. Select the top face of the base plate, choose the XY plane from the origin drop-down and click Create Sketch. Using Center Diameter Circle, draw two concentric circles of Ø40 mm and Ø120 mm on the X-axis. With Sketch Dimension, set the distance between the centre of the circles and the vertical side of the profile to 150 mm.

Step 9. Select Create → Line and draw a horizontal line from the circumference of the circle, with its starting point in line with the centre and its end point on the profile. Repeat this on the other side.

Step 10. Choose Modify → Trim and remove the part of the outer circle that lies on the profile. Finally, join the two lines with a vertical line.

<img width="552" height="345" alt="Step 10" src="https://github.com/user-attachments/assets/59baaad8-fd9b-4a76-8619-be0b771b41e5" />

Step 11. Click Finish Sketch, choose Create → Extrude, select the circular profile and extrude it upward by 30 mm. Click OK to form the side arch. Then open Modify → Press Pull and pull the side face of the new extruded profile toward the main arch by 5 mm.

<img width="333" height="282" alt="Step 11a" src="https://github.com/user-attachments/assets/616f8231-cb07-40dd-8fe5-e1f700df22bc" />

<img width="451" height="246" alt="Step 11b" src="https://github.com/user-attachments/assets/16c83e42-61e8-4347-9408-4f980c042762" />

Step 12. Choose Create → Mirror, select the small arch on the right side as the object and the YZ plane (left side view) as the mirror plane. Click OK to complete the model.

<img width="570" height="292" alt="Step 12" src="https://github.com/user-attachments/assets/1cc0ecac-3363-424b-9a6c-e02dee2a201e" />

Step 13. Save the completed 3D model using File → Save and give it a suitable file name.

Step 14. Go to Design → Drawing → From Design to generate the engineering drawing of the completed model.

Step 15. Select the required drawing standard, sheet size and orientation. Place the base view of the component on the sheet.

Step 16. Choose Projected View, click on the base view and place the front, top and right-side views in their proper positions.

Step 17. Place an isometric view in a free area of the sheet to show the completed 3D model.

Step 18. Use the Dimension tool to add all the required dimensions and annotations, including 420 mm, 300 mm, 150 mm, 110 mm, 60 mm, 120 mm, 30 mm, Ø40 mm, Ø20 mm, R60 mm and R110 mm.

Step 19. Save the finished drawing.

## OUTPUT:

<img width="642" height="312" alt="Output 1" src="https://github.com/user-attachments/assets/acb16250-b6b2-49ed-b653-db2ff0e3befe" />

<img width="857" height="612" alt="Output 2" src="https://github.com/user-attachments/assets/3f3058a6-d4d5-4a89-bbbf-fc05c9ad54ae" />

## RESULT:

Thus, 3D model is created from orthographic projection.
