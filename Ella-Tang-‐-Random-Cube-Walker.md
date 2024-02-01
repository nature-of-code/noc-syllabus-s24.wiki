https://editor.p5js.org/jt3908/sketches/_llE56zMc

For this assignment, I created a random cube walker in 3D space using WEBGL. 
<img width="1058" alt="Screenshot 2024-01-31 at 9 39 12 PM" src="https://github.com/nature-of-code/noc-syllabus-s24/assets/106136992/1a050351-fb14-447d-8463-2c724faaa3ce">

Overview: 
* Mouse clicked to start and reset the sketch. 
* The cube is being generated adjacent to each other in random direction(x, y, or z) while in the visible area(canvas). If it exceeds the visible area, the next cube will be placed randomly at a place in visible area.
* The red, green, and blue value of the cube is generated according to the moving direction. 
* The alpha value is generated based on the amplitude of the audio (the higher the amplitude, the greater the alpha value) and the number of cubes (when a threshold is reached, toggle the range of alpha value).
