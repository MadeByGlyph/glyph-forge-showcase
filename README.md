# GLYPH Forge

GLYPH Forge is a local CAD studio for Windows. Design a part in millimeters, inspect it in 3D and export it for printing or further CAD work.

## Field case 01

This enclosure starts with a 100 × 66 × 32 mm body. The **Exploded** view lifts the lid so you can see the mounting posts and front opening. Change the wall thickness, post spacing or number of vents and the preview updates as you work.

![GLYPH Forge showing the enclosure dimensions beside a teal case and its seven-slot lid](screenshots/field-case.png)

Switch to **Assembled** to see how the lid sits on the body. This design leaves 0.3 mm of clearance on each side. You can also isolate the body or lid to inspect a single part.

![Assembled Field case 01 with rounded corners, a vented lid and a rectangular front opening](screenshots/assembled.png)

## Brackets and twist vessels

| Mounting bracket | Twist vessel |
| :--- | :--- |
| ![Right-angle bracket with mounting holes](screenshots/bracket.png) | ![Open vessel with eight sides that twist as they rise](screenshots/vessel.png) |
| Adjust hole diameter and spacing on a 56 × 38 × 45 mm bracket. | Change the twist angle, side count and taper of a 95 mm tall vessel. |

For a custom part, combine boxes, cylinders and spheres. For example, add a cylinder to a base plate, then cut a smaller cylinder through both to make a mounting hole.

## Editing and export

With Ollama running locally, you can draft a change in plain language, such as “Make the case 120 mm wide and give it five vents.” Inspect the result in the preview or choose **Undo draft** to restore the previous dimensions.

**Export parts** saves each part separately in STEP, STL, OBJ and 3MF. The editable design JSON lets you reopen that revision and adjust the dimensions for the next print.

## Create from a prompt or photo

### December 30, 2026

**Create new** turns a description into CAD features you can edit individually. In this example, Forge added a cylinder and cut a hole through its center. The washer measures 40 mm across and 6 mm high. Expanding either feature reveals its dimensions, position and rotation.

![A washer in GLYPH Forge with the local prompt, editable operations and measured dimensions](screenshots/freeform.png)

**Search & build** looks up a subject on Wikipedia and builds a model from the first suitable Wikimedia Commons photo. **Browse photos** lets you inspect the source and choose a different reference. **Add photo** starts from an image on your computer.

Use a front-facing portrait for a bust, a clear silhouette for a freestanding sculpture, or a photo for a flat-backed relief. Forge estimates depth on the PC and fills in hidden surfaces. A single photo leaves the back and sides approximate.

In the first end-to-end web test, Forge exported a 120 mm bust. Reopening the STL, OBJ and 3MF files confirmed that each contained one closed solid at the requested height. The physical print is untested.
