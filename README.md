# ATCM-2355-Final_Ramona-Ortiz
**Description**
  For this project, you may use either a touchscreen device or a computer to use the program. The 
site uses randomly generated colors, points, as well as mouse tracking to create a completely 
unique piece of adaptive art per iteration. The main interactions taking place are the creation of 
the dots, lines connecting to the mouse in real time, the storage of said line positions, and combinations of the randomly generated colors for the background. . In the end, this page is meant to be used to freely express oneself with the random creation that a computer can generate. 
**Concept Link**

https://www.figma.com/design/oXzfxkABYB2NHIZqkVh1Ww/Line-That-Follows-Concept?node-id=0-1&t=KIHHePoRHHTfq7v7-1

**Primary Interactions**
Space Bar/New Dot Button: Creates a randomly generated point with a new randomly generated color
Left Click/Double Tap Screen: Choose a point to set the lines endpoint
Mouse movement/Dragging across the screen: Live update of the hovering location

**Technologies**
Main technology that was used was Figma for the concept, VSCode to type the code out, and occasionally ChatGPT for help on finding out how to implement certain aspects. 

**Design Approach and Decisions**
Originally, I wanted to have a line that slowly follows the mouse and drags a line creating unpredictable curves and such to create the art. However, the line always seemed to not be complete, and lag behind, creating an uneven pattern, so I pivoted the final product. Instead of having the line lag behind and create curves, I decided to have the endpoint of the line constantly be attached to the mouse, allowing for precise movement, however the random starting point still applies. I also decided to add the value of each color together to form an overall average of the colors for the background. This allowed the piece to start completely original, but in the end would always seem to end similarly, both with color and line locations. 

**Accessibility**
To accommodate for touchscreen devices, I added a button that only appears if the website detects a touchscreen. This button replaces the space bar to create a new line, while double tapping the screen in any location places the endpoint. 

**Course Connections**

Chapter 8/Week 12: Randomly Generated color range and variations
Chapter 4: creating a pixel grid to place the points on
Chapter 5: Storing of data throughout the websites lifespan. 

**Credits**
Coder: Ramona Ortiz-Arrieta
Testers: Kylo Ortiz-Arrieta (Brother), Alex Vo (Roommate)
Professor: Ayaz Ismail at University of Texas at Dallas

**ChatGPT was used to clean code up, as well as help with aspects such as color generation, storing of the lines locations, and combining of the colros for background**
