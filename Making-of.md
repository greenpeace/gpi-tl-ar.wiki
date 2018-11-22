# Planning
## Tools
- Unity
- Unreal Engine
- SketchUp 
- Blender

## Output
### Option 1
Variables affecting carbon footprint possible to calculate: Household (electricity, natural gas, oil, coal, propane); Flights (hours, distance, via other destination); Car & Motorbike (mileage, EU/US car database); Bul & Rail (bus, coach, local/commuter train, tram, subway, taxi); Secondary carbon footprint (Food & drink products, pharmaceuticals, clothes/textiles, computers & IT, television/radio, motor vehicles, furniture, hotels/restaurants, recreational/sport activities).

Start with a few questions in a form : 
- Travel e.g. “how many flights do you take a year?”
- Consumption e.g.“how much meat do you eat?”

Aerial view of a rainforest - user input for personal carbon footprint (day/week/month/year) (plane journey/train journey/car journey/motorbike journey). Brainstorm for how design could look: 
<p align="center">
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image6.jpg" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image11.png" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image17.jpg" width="200" height="200"/>
  <br>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image18.png" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image22.png" width="200" height="200"/>
</p>

- Islands: Three options of views of Island: pre-carbon footprint; post-carbon stomping; ideal/realistic carbon-treading. Inspiration:
<p align="center">
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image2.jpg" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image7.jpg" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image12.jpg" width="200" height="200"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image15.png" width="200" height="200"/>
</p>

- Trees: low-poly trees to keep rendering cost low:
<p align="center">
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image4.jpg" width="200" height="200"/>
</p>

- Solutions page/ways to minimise carbon footprint: https://www.carbonfootprint.com/minimisecfp.html
- FB/social media upload of your own footprint. 
- Could also have comparison of your own average/average pp of your country/average pp worldwide and worldwide target?


### Option 2
- Getting information from flightradar24.com to produce an AR program whereby when you point to the sky with your phone, within a certain set range, airplane(s) will appear.
- Airplane will then show live data of how far it has travelled and translate that into its carbon footprint and the amount of trees that have been damaged/used by the plane at that given time.
- Possibility to click on the data of a plane and redirected to another page/stay on page where shows you a visual of all of the trees.
- Example from flight24tracker

### Decision
We decided on Option 1, since there already existed a project/app similar to Option 2, and Option 1 seemed more independent from flight schedules. 

## Plan for first iteration
<img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image10.jpg" width="800" height="800"/>
<img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/rotated.jpg" width="800" height="600"/>

## Meetings
### 24.10.18
<p align="center">
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image16.jpg" width="600" height="600"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image3.jpg" width="300" height="300"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image9.jpg" width="300" height="300"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image1.jpg" width="300" height="300"/>
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image8.jpg" width="300" height="300"/>
</p>

### 25.10.18
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image21.jpg" width="800" height="600"/>

### 26.10.18
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image19.jpg" width="600" height="800"/>

### 29.10.18
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image14.png" width="800" height="600"/>

### 05.11.18
  <img src="https://github.com/greenpeace/tl-ar/blob/master/assets/wiki/image5.jpg" width="600" height="800"/>

## Development
### Nice to have modeling:
- Define workflow for exporting model with ambient occlusion to obj, mtl, texture map. [done]
- Flowing and animated water from one island to another
- Oil spill animation

### Programming:
- Dynamically: 
  - Add trees to grassland [done]
  - Add oil to main island [became a coal mine]
  - Add plastic to water [water colour changable]
- Button to take picture of canvas and add it to a tweet/fb post [done]
