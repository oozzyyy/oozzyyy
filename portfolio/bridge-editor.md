# Bridge Editor

> **Collaborative school engineering project · Python · Django · Three.js**

A web application that helps users choose a suitable bridge type and explore a 3D bridge model. The project was developed as a collaboration; Ivan Zh was one of the project team members.

## The experience

```mermaid
flowchart LR
    A["Bridge requirements"] --> B["Five-question selection flow"]
    B --> C["Recommended bridge type"]
    C --> D["3D model preview"]
    D --> E["Adjust dimensions and camera"]
```

*Diagram: the application's user-facing flow.*

## Project highlights

- A five-question selection flow considers span, load, location, material and priority.
- The application recommends a pedestrian, arch or suspension bridge type based on the responses.
- An interactive Three.js preview allows users to adjust width and height and rotate the camera.
- A Django backend integrates the selection flow with session-based responses.
- The website includes project information and bridge examples.

## Technology

`Python` · `Django` · `SQLite` · `Three.js` · `JavaScript` · `HTML` · `CSS`

## Scope and ownership

This was a team project, not a claim of sole authorship or a certified engineering design tool. The case study describes existing project functionality; it is not a public release of the original application. The original source code, database, 3D models and team assets remain private.

[Back to portfolio](README.md) · [Rights and usage](LICENSE)
