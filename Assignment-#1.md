In this assignment I attempted to play with motion as well as colors!

Full Project [https://editor.p5js.org/contactsashabonds/sketches/D3SykJhy4](https://editor.p5js.org/contactsashabonds/sketches/D3SykJhy4)


let particles = [];

function setup() {
  createCanvas(600, 400);
  for (let i = 0; i < 5; i++) {
    particles.push(new Particle(random(width), 
                            
                                random(height)));
  }
}

function draw() {
  // Set background color based on the position of the mouse
  let bgColor = map(mouseX, 0, width, 0, 255);
  background(bgColor, 150, 200);

  for (let particle of particles) {
    let gravity = createVector(0, 0.2);
    particle.applyForce(gravity);

    let wind = createVector(0.1, 0);
    particle.applyForce(wind);

    particle.update();
    particle.display();
    particle.checkEdges();
  }
}

class Particle {
  constructor(x, y) {
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
    this.mass = 10;
  }

  applyForce(force) {
    let f = force.copy();
    f.div(this.mass);
    this.acceleration.add(f);
  }

  update() {
    let mouse = createVector(mouseX, mouseY);
    let dir = p5.Vector.sub(mouse, this.position);
    dir.setMag(0.5);
    this.acceleration.add(dir);

    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }

  display() {
    fill(0);
    ellipse(this.position.x, this.position.y, this.mass * 2, this.mass * 2);
  }

  checkEdges() {
    if (this.position.y > height) {
      this.position.y = height;
      this.velocity.y *= -0.5;
    }
    if (this.position.x > width || this.position.x < 0) {
      this.position.x = constrain(this.position.x, 0, width);
      this.velocity.x *= -0.5;
    }
  }
}

