## Core Features

- Bubbling touch events (a node can request to receive its children events)
- Reduce boilerplate code required to set an interactive node (Listening to its own touch events)
- Reduce boilerplate code required to setup a scene and respond to touch events
- Support providing ofCamera to TouchManager to respond to touch events in 3D. This will also enable easy panning, zooming, etc. inside the scene.
- Support FBO nodes that render only on change (optimization).
- Layer Masking (?)

## ofxInterface components
A rendering engine should be integrated (could be nanovg) in order to make some components part of ofxInterface core.

- Text Area View
- Button View
- Toggle View
- Image View
- Scroll View (horizontal, vertical, both)
- Animated gif View
- Video View
- Lambda View (takes draw,update, and touch functions as lambdas)

## Documentation and Examples
