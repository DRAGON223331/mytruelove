Yara Date - Performance + Waiter Delivery Update

Changes:
- Reduced GPU render resolution moderately and removed the canvas CSS filter.
- Converted the skyline buildings into one InstancedMesh, keeping the individual 3D building silhouettes and instanced windows.
- Reduced the number of stars and real point lights; hanging bulbs keep their emissive glow sprites.
- Waiter now walks to the service counter, picks up the requested items on a tray, walks to the correct table, places the food, then returns.
- The rose is hidden at the start. When the partner whose role is "she" joins, a 4-second timer starts; the waiter collects the rose and delivers it to the table.

Keep index.html and date-cover.webp together. Open index.html or deploy the folder as before.
JavaScript syntax checked with Node.js. Please test the live 3D scene in the target browser/device for actual FPS and animation behavior.
