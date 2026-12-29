# MechCore Legacy

A robot arm simulator that runs in the browser. Move the joints by hand, or tap a target and let the math do it.

## What it does

- Sliders for three joints: shoulder (-20 to 180 degrees), elbow (-150 to 150 degrees), and wrist (-90 to 90 degrees).
- A gripper slider (0% closed to 100% open) plus an Open/Close button.
- Click or tap anywhere on the canvas to set a target. Inverse kinematics works backward from the target to find the shoulder and elbow angles, then the arm animates there.
- If the target is outside the 52 cm reach, the arm stretches as far as it can and the page tells you it is too far.
- Preset poses: Home, Reach Forward, and Pick Up, with smooth animation.
- Live readouts: hand X, hand Y, and distance from the base, all in centimeters.
- The arm, joints, gripper, grid, and reach circle are all drawn with code on a canvas.

## How to use

Open `index.html` in any browser. No install, no internet needed. It also works on GitHub Pages as a single file. Move the sliders, or tap a target inside the dashed circle.

## Tech

- One HTML file with inline CSS and JavaScript.
- Forward kinematics for drawing, inverse kinematics (law of cosines) for click targets.
- No external images, no libraries, no CDN.
- Design: black, white, and one red accent. Responsive for phone and computer.

## Honest disclosure

AI built this initial version at Nemour's request. No Hackatime time is claimed for this initial version. Nemour will edit, learn from, and change this code in VS Code himself before shipping it to Hack Club PHANTOM.
