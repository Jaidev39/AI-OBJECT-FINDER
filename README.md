# AI Object Finder

> Early prototype built in 2020–2021 while learning JavaScript, p5.js, and ml5.js.

A webcam-based object-finding prototype that detects objects in real time and alerts the user when a requested object is found.

## Overview

The app captures webcam video, runs object detection with the COCO-SSD model through ml5.js, draws detection boxes and confidence labels, and compares detections against a user-selected target.

When the requested object is found, the prototype stops the camera flow and uses the browser Speech Synthesis API to announce that the object was found.

## Tech stack

- JavaScript
- p5.js
- ml5.js
- COCO-SSD
- Browser webcam capture
- Web Speech API
- HTML/CSS

## Status

Educational computer-vision prototype. It is intended as a demonstration of real-time object detection and accessible feedback, not as a production-grade safety or navigation system.

## Run locally

Serve the repository with a local static web server and open the page in a modern browser with camera permission enabled.
