# The Lighthouse

**First-person horror game · Unity 6 · C# · In development**

A lighthouse has gone dark on a fogbound island. From the pier, make your way to the keeper’s house, tune the radio and contact dispatch.

**[Download the 42-second gameplay clip (MP4)](https://github.com/david-daveee/The-Lighthouse-Showcase/raw/refs/heads/main/The-Lighthouse-gameplay.mp4)**

![The pier and boat on the island’s shoreline](Screenshot%202026-12-22%20134404.png)

## What I built

I’m [David Nalivkin](https://github.com/david-daveee), the developer of The Lighthouse. I built the first-person controls, object interactions and audio systems in C#. I also modeled parts of the island in Blender and set up the lighting and fog in Unity’s Universal Render Pipeline (URP).

### From exploration to a radio call

The radio sequence brings several of these systems together. The player sits down, turns the tuning knob with one hand and picks up the microphone with the other. The conversation with dispatch appears on screen. When the player leaves the radio, the character puts the microphone back.

| At the radio | Talking to dispatch |
| --- | --- |
| ![First-person view of the player operating the radio](Screenshot%202026-12-22%20134636.png) | ![Radio conversation with on-screen dialogue](Screenshot%202026-12-22%20134642.png) |

### Gameplay systems

| System | Implementation |
| --- | --- |
| Object interaction | A raycast from the first-person camera identifies the object in focus. Doors swing on their hinges, while the radio starts a seated interaction. |
| Objectives and dialogue | On-screen prompts show the current task. Subtitles carry the keeper’s thoughts and the conversation with dispatch. |
| Footsteps | The surface underfoot determines which sounds play as the player moves between wood, stone, gravel and earth. |
| Environmental audio | Audio zones change the balance of wind and waves as the player moves inland or enters the house. Randomized creaks and rope sounds break up the rhythm at the pier. |
| Boat movement | Procedural pitch and roll keep the moored boat moving with the water. |

## Island and interiors

| Crossing the bridge | Beneath the bridge |
| --- | --- |
| ![Bridge along the island path](Screenshot%202026-12-22%20134256.png) | ![View from beneath the bridge](Screenshot%202026-12-22%20134329.png) |
| **Opening the door** | **Radio station** |
| ![First-person door interaction](Screenshot%202026-12-22%20134513.png) | ![Radio equipment inside the keeper’s house](Screenshot%202026-12-22%20134633.png) |

<details>
<summary>Main menu</summary>

![The Lighthouse main menu](Screenshot%202026-12-22%20135413.png)

</details>

## Repository scope

This public portfolio contains gameplay footage and screenshots from a work in progress. The C# source code and Unity project files are private.
