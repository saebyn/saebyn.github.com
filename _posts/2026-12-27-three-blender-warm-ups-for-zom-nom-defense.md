---
layout: post
title: "Three Blender warm-ups for Zom Nom Defense"
date: 2026-12-27 08:00
comments: true
tags:
- blender
- godot
- gamedev
- zom-nom-defense
---

How much time should I spend modeling the back of a guardrail?

I'm fairly sure I could lose a Sunday morning to it. What I'd like to find out is how much of that work I can actually see from the camera in [Zom Nom Defense](https://github.com/saebyn/zom-nom-defense).

So here's an excuse to spend 15 or 20 minutes in Blender. Pick one prop, practice one technique, and put the result in Godot. Once it's in the game, zoom out to where you'd normally play. If you have to zoom back in to figure out what you made, you've got a pretty good idea of what to work on next.

I also want to try giving the same three jobs to OpenCode. There's a little experiment at the end of the post if you want to play along.

## Before you start

Use a fresh scene for each exercise. Delete the default objects and press `Shift S` → **Cursor to World Origin**. Measurements are in meters, in X, Y, Z order. I'm using Blender's default keymap. When you set an object's **Dimensions** in the `N` panel, follow up with `Ctrl A` → **Scale** in Object Mode.

For each trip to Godot, select just the finished prop in Object Mode. Use **File → Export → glTF 2.0**, choose **glTF Binary (.glb)** and check **Selected Objects**. Save it in your Godot project and drag it into a test scene at scale 1. Keep a survivor handy for scale. These are scenery, so leave collision off.

## 1. A battered roadside guardrail

The car in the first scenario has had a rough day. I'd like a stretch of highway where you could make a reasonable guess as to how that happened.

**The exercise** is to make a two-meter section of corrugated steel, repeat it five times with an Array modifier, then swap out just the middle section for a dented one.

1. Add a 2 m plane at the origin. Press `Tab` and do the following in Edit Mode so the origin stays on the ground at the start of the rail. Stand the plane up with `R X 90`, shrink it with `S Z 0.18`, then move it with `G X 1` and `G Z 0.63`. You should have a 2 m strip running along X, from 45 to 81 cm off the ground.
2. Hover over a short edge and use `Ctrl R` to make **five** horizontal loop cuts. Click to accept the count, then right-click to center them. In Edge Select mode (`2`), deselect everything and Shift-select the four new horizontal edges on either side of the middle cut. Move those four edges together with `G Y 0.06`. Look down the length of the rail with `Numpad 3`. You should see two ridges with a valley between them.
3. Back in Object Mode, add **Solidify** with thickness 0.015 m and offset 0. Give the rail a galvanized gray material. Add a darker post using a cube with dimensions 0.12 × 0.12 × 0.85 at location (0.15, −0.06, 0.425). Give it a 0.01 m bevel.
4. Select both parts, duplicate in place with `Shift D` and right-click, then hide the copies with `H`. Apply each modifier on its original object. Select the post, Shift-select the rail, and join with `Ctrl J`. Add an **Array** with count 5. Turn off Relative Offset and use a Constant Offset of (2, 0, 0). Check the seams along all ten meters, then remove the Array. Export the single section as `guardrail.glb`.
5. Duplicate the section with `Shift D`, right-click to leave it in place, and isolate the duplicate with `Numpad /`. In Edit Mode, make three evenly spaced cuts across the rail with `Ctrl R` over a long edge. Deselect everything, then Alt-click an edge on the center loop. Enable proportional editing (`O`) with **Connected Only** so the post stays put. Use `G Y` and the mouse wheel to keep the influence just inside the ends. Push the middle about 30 cm toward the road. Turn proportional editing off and export the duplicate as `guardrail_dented.glb`.

**In Godot**, place five sections at X = 0, 2, 4, 6 and 8. Use the dented one at 4. Can you spot the impact from the game camera? Now get down to road level and look along the top edge. A gap at either end of the dent means the bend reached too far.

<!-- Playtest: Note which direction faces the road and how wide the bend needed to be. Add a capture of the five sections with the replacement in place. -->

## 2. A desert agave

One leaf ought to be enough to make a whole plant. The interesting bit is getting the second row of leaves to show up in the gaps in the first.

1. Add a cube with dimensions 0.18 × 0.60 × 0.08. In Edit Mode, move all the geometry with `G Y 0.30` and `G Z 0.04`. The near end of the leaf now sits at the plant's center.
2. Put a loop cut halfway along the leaf with `Ctrl R`, click, then right-click. Raise that loop with `G Z 0.12` and widen it with `S X 1.4`. In Vertex Select mode, use X-ray (`Alt Z`) to box-select all four vertices at the far end. Move them up with `G Z 0.38`, then use `M` → **At Center** to make a point. Select the four vertices at the base and narrow them with `S X 0.4`.
3. Give the leaf a muted teal material. Select the whole leaf with `A`. Press `.` and choose **3D Cursor** as the pivot. In top view (`Numpad 7`), press `Shift D`, right-click, then `R Z 45` and Enter. The new leaf should swing around its base. If it spins around its belly, check the pivot before going any further.
4. With just the new leaf selected, repeat that duplicate-and-rotate sequence six more times. You should have eight leaves. Select all eight, duplicate once in place, then use `S Shift Z 0.6`, `S Z 1.45` and `R Z 22.5`. Assign a lighter sage green to the selected inner leaves. The half-step rotation is what puts their tips between the outer ones.
5. Restore the pivot to **Median Point**, turn off X-ray, and use **Shade Flat** in Object Mode. Export as `agave_01.glb`.

**In Godot**, look for a plant about 1.2 m across and 60 cm tall. Check for floating leaves at ground level, then look for distinct spikes and a light center from above. If you've got another minute, scatter a few along the shoulder with a `MultiMeshInstance3D`. Vary the rotation and scale (0.8 to 1.2) and keep them clear of building sites and zombie paths.

<!-- Playtest: Compare the straight and staggered crowns from the same view. Add the game capture and note whether the second tier earns its keep. -->

## 3. A campground ranger booth

Over at the campground I'd like a little booth with a big green roof. The fun part of this one is that you can put a window in each wall with a single inset.

1. Make a cube with dimensions 1.8 × 1.8 × 2.4 and set its Z location to 1.2. Give it a faded ochre material. In Edit Mode, hover over a vertical edge and make two horizontal loop cuts. Center them as before. With both loops selected, use `G Z 0.3` to raise the window band.
2. Switch to Face Select (`3`) and select the four middle faces, one on each wall. Press `I` and move the mouse a little. Watch a corner as you press `I` again to toggle **Individual**. In one mode the border wraps around the building. In the other, a strip of wall appears on either side of the corner. Keep the one with four separate frames, type `0.09` and press Enter.
3. With the four panes still selected, choose `Alt E` → **Extrude Faces Along Normals** and enter `-0.08`. That recesses each window 8 cm into its own wall. Assign the panes a dark blue-gray material with a little gloss. Leave it opaque. Nobody has to furnish the booth today.
4. In Object Mode, add a cube with dimensions 2.4 × 2.4 × 0.2 at Z = 2.5. In Edit Mode, select just the top face. Extrude it upward 35 cm with `E 0.35`, then use `S 0.35` to taper the roof. Give it a forest green material and use flat shading. Select both objects and export as `ranger_booth_01.glb`.

**In Godot**, put the booth beside the campground path. It should be 2.95 m tall with the sills about 1.19 m above the ground. Walk a survivor past it and check the sill height. Orbit a corner to check the frames, then go back to the game camera. How much of the dark window band can you still see under that overhang?

<!-- Playtest: Add the corner view and the gameplay view. Note any adjustment to the overhang or sill height. -->

## What if I give the same job to OpenCode?

There's a difference between wanting to get better at Blender and wanting ten meters of guardrail before I get back to working on the game. Most Sundays I'd like to do both.

The reason to make the first one by hand is that I get to see *which decision mattered*. Toggling Individual while watching the corner of the booth takes a second. Now I know what to look for the next time a window eats the corner of a building.

What I'm curious about with OpenCode is how much of that decision I have to put into words. If I ask for a dented guardrail, will I get a piece I can drop into the middle of an existing run? How much more do I have to say before I can move the dent? If I can spend five minutes describing the constraints and get a few usable variations back, that's time I could spend trying them out along the road. If I spend the rest of the morning fixing the seams, I'd like to know that, too.

### Give it the same brief

Save the hand-built version and open a fresh Blender scene. For this pass, you can use [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) to let [OpenCode](https://opencode.ai/docs/mcp-servers/) work in that scene. The add-on can run Python in Blender, so use a scratch file and review what you let it run.

If you already have a working connection, skip ahead to the cube. For a fresh setup with `uvx` installed, close Blender and run `uvx mcp-for-blender install-addon`. Reopen Blender and check the **MCP for Blender** tab in the `N` sidebar. Start the server there if needed. In a scratch project directory, register the local server once and check the connection.

```sh
opencode mcp add blender -- uvx mcp-for-blender
opencode mcp list
```

Remove the camera and light. Rename the default cube to `Warmup` and ask OpenCode to list the objects in the current scene without changing anything. Once it can see `Warmup`, delete the cube. Use a fresh scene and a new chat for each prop. Start with this prompt and append one of the briefs below. Leave out the numbered instructions and your screenshots for the first pass. I want to see how it chooses to build the thing.

> Use Blender MCP to model the prop below in the open, empty scene. Use meters, simple flat colors and geometry you create here. Keep the model editable. No downloaded assets or collision. Inspect the result, tell me its dimensions and explain how you'd change it. Leave it open for me to inspect and export.

- **Guardrail.** Make two interchangeable 2 m sections along X, one straight and one with a 30 cm dent in the middle. Each has a corrugated gray steel rail 45 to 81 cm above the road and a darker 85 cm post near the start. Keep the ends identical. Put each origin on the ground at its starting end.
- **Agave.** Make a desert plant 1.2 m wide and about 60 cm tall. Give it eight pointed teal leaves and a smaller, taller crown of eight lighter leaves staggered between them. Put the base at the origin.
- **Booth.** Make a 1.8 m square ochre booth with 2.4 m walls, a recessed dark window on each side and solid corners. Give the panes 9 cm frames, 8 cm of depth and 1.19 m sills. Add a 2.4 m square green canopy with a tapered top. Overall height is 2.95 m.

### Now change one thing

Save the first attempt before asking for fixes. Export it to a separate folder and swap it into the same spot in Godot. Leave the camera and lighting alone. Take a screenshot of each version and a wireframe view in Blender. Time the hand-built version too. For the OpenCode run, jot down the model, how long you spent giving directions, how long you waited and how much cleanup you did yourself.

Then try the same small change on both versions.

- Move the dent 25 cm along the rail. Do both ends still line up?
- Make the outer leaves a third wider. How many leaves do you have to edit?
- Pull the roof in 15 cm on each side. Can you see more of the windows from above?

<!-- Comparison: For each pair, add the first-pass captures, what changed after the follow-up, and any manual repairs. Include the actual prompt if it differed. -->

If one version takes longer to change, look at the wireframes and ask why. Are the leaves independent copies, or do they share a mesh? Did one keep a modifier around that the other applied? Ask OpenCode to show you how it made the part that surprised you, then try that trick yourself.

That's the bit I'm most curious about. The next time I sit down to make a prop, what will I want to do myself, and what will I be happy to hand off?

<!-- After both passes: Answer with one concrete example from the game and one thing worth practicing again in Blender. -->
