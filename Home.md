# Welcome


## setup

--> https://discoverthreejs.com/book/introduction/get-threejs/

``` 
npm create vite@latest
Need to install the following packages:
create-vite@5.4.0
Ok to proceed? (y) 
✔ Project name: … threejs
✔ Select a framework: › Vanilla
✔ Select a variant: › JavaScript

Scaffolding project in /Users/lisa/threejs...

Done. Now run:

  cd threejs
  npm install
  npm run dev

lisa@MacBook-Air-van-Lisa-vdh ~ % cd threejs
lisa@MacBook-Air-van-Lisa-vdh threejs % npm install

added 11 packages, and audited 12 packages in 2s

3 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
lisa@MacBook-Air-van-Lisa-vdh threejs % npm run dev

> threejs@0.0.0 dev
> vite


  VITE v5.3.4  ready in 387 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

## first object
 

Dit is wat je ziet met onderstaande code:

![ScreenRecording2024-07-17at15 45 45-ezgif com-optimize](https://github.com/user-attachments/assets/545189bf-189c-4cdf-adfc-0e5d68b771ef)



```js
import * as THREE from 'three';

// STAP 1: setup
// threejs heeft altijd een scene, camera en renderer nodig. 
// de scene kan je zien als een soort container waar al je objecten, cameras en lights in zitten

const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(75,window.innerWidth / window.innerHeight, );
// PerspectiveCamera( FOV , aspect ratio , 0.1, 1000, view frustrum x 2)
// View frustrum: controls which objects are visible to the camera -> nu: vrijwel alles

const renderer = new THREE.WebGLRenderer({
    // renderer moet weten welk dom element gebruikt moet worden
    canvas: document.querySelector('#bg'),
})

renderer.setPixelRatio(window.devicePixelRatio);
// maakt het canvas full screen
renderer.setSize(window.innerWidth, window.innerHeight);
// de standaard positie van de camera is in het midden van de scene, 
camera.position.setZ(30);

renderer.render( scene, camera );


// STAP 2: geometry !
const geometry = new THREE.TorusGeometry( 10, 4, 16, 100);

// 2.a geef het materiaal
// dit basic materiaal heeft geen light source nodig, veel andere materials wel
const material = new THREE.MeshBasicMaterial({ color: 0xFFAA00, wireframe: true});
const torus = new THREE.Mesh(geometry, material)

scene.add(torus)

// optie a: render opnieuw aanroepen
// renderer.render(scene, camera)

// optie b: functie maken

function animate() {
  requestAnimationFrame(animate);

  // anaimtie toevoegen

  torus.rotation.x += 0.01;
  torus.rotation.y += 0.0005;
  torus.rotation.z += 0.03;


  renderer.render(scene, camera);
}

animate();
```


#### uitleg

**new THREE.TorusGeometry(radius, tubeRadius, radialSegments, tubularSegments);**

* Radius (10): This is the radius from the center of the torus to the center of the tube. In your case, it means the main ring has a radius of 10 units.

* Tube Radius (4): This is the radius of the tube itself. In your case, the tube that makes up the torus has a radius of 4 units.

* Radial Segments (20): This parameter defines how many segments make up the circular cross-section of the torus. A higher number means the torus will be more detailed and smoother. With 16 radial segments, the circular cross-section is divided into 16 segments.

* Tubular Segments (100): This parameter defines how many segments are used to create the tube along its length around the main radius of the torus. A higher number means the tube will be smoother and more detailed. With 100 tubular segments, the tube is divided into 100 segments along its path around the torus.


## back again

oke ben terug van vakantie (was heerlijk, lief dat je het vraagt) en wil er meteen weer lekker in duiken! Ik wilde in eerste instantie graag threejs gebruiken voor mijn persoonlijke website die ik ook wil gebruiken om een stage te scoren komend jaar. ik had een gaaf idee, maar geen idee hoe ik het zou moeten maken. nu kwam ik [dit voorbeeld](https://codesandbox.io/s/9s2wd9) tegen wat met reacht three fiber is gemaakt en er heel erg op lijkt, dus misschien kan ik kijken of ik daar iets mee kan??? misschien wel weer snel hoog gegrepen maaar uh ja 


oke [dit](https://codesandbox.io/s/5w35n6) is ook wel vet. plus een [extra](https://codesandbox.io/s/ssbdsw) voorbeeld hiervan

[very cool
](https://codesandbox.io/s/ballpit-mvkqs)
##### Bronnen

1. [fireship: three.js beginner tutorial](https://youtu.be/Q7AOvWpIVHU?si=2u2UA0V4vopiNjw6)

2. [three.js journey: shaders](https://threejs-journey.com/lessons/shaders#fragment-shader)

3. [Grote lijst met heeeel veel bronnen](https://github.com/AxiomeCG/awesome-threejs?tab=readme-ov-file)

4. [Neocities page met gave threejs sketches](https://mrdoob.neocities.org/)