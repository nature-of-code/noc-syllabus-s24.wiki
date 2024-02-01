I spent Winter break in rural Vermont. I noticed that stepping on ice is really satisfying. I took a photo:

<img width="478" alt="ice" src="https://github.com/nature-of-code/noc-syllabus-s24/assets/142694716/eb7a0b14-04b8-4266-9a2b-dc0db5d11427">

I was also inspired by this video I found on YouTube: https://www.youtube.com/watch?v=dddAYHLHlyA

I wanted to replicate this feeling in p5.js. MousePressed would become your foot crunching the ice. I thought Perlin Noise would be a nice way to accomplish this because there's some natural curvature in the cracking of ice. 

I started off with the Nature of Code's perlin noise walker: https://editor.p5js.org/natureofcode/sketches/qyNwGUy59

Then I altered the walker to become a line instead of a series of circles, which would mimic cracking. 

https://github.com/nature-of-code/noc-syllabus-s24/assets/142694716/6383e7bc-ca3f-4d8b-8983-98be6a9eadb4

I then altered the coordinates to mouseX and mouseY. 

https://github.com/nature-of-code/noc-syllabus-s24/assets/142694716/cf5d8b44-4b20-430b-9b80-ab4b5726bcb0

However, I was unhappy that all of the lines moved when mousePressed, instead of just the new ones. I fixed this by adding a variable called 'numWalkers'. Because numWalkers would choose a value between 1 and 2, only the 1 or 2 newest walkers would be pushed to step. Also, by variating between one or two lines, the ice-cracking effect felt more unpredictable and realistic.

function mousePressed() {
  let numWalkers = int(random(1, 2));
  for (let i = 0; i < numWalkers; i++) {
    walkers.push(new Walker(mouseX, mouseY));
  }
}

https://github.com/nature-of-code/noc-syllabus-s24/assets/142694716/566110aa-9d15-4153-86a1-b0245027e6f9

I then limited the movement to the 50x50 pixel area where the mouse was originally pressed, because this is the way ice cracks; if you step on one area, a different side of the ice won't crack. Also, because all of the lines are connected, this creates cool geometric effects when the lines meet each other. Here's the final!

https://editor.p5js.org/Noelledarts/sketches/AgLy3UOZG

