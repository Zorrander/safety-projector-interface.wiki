## Contents
* [Views](#views) 
* [Display areas](#display-areas)
* [Interacting with projected elements](#interacting-with-projected-elements)
* [Object detection](#object-detection)
* [Multiple projectors](#multiple-projectors)
* [Multiple cameras](#multiple-cameras)
* [Flow Chart](#flow-chart)

## Views

Three different views can be used for visualization. There is the projector views of course but also a camera view that overlays projected elements with depth information and robot view in Rviz creating markers for elements in the world coordinates frame.

## Display areas

They represent areas in which the robot can project elements. They allow to visualize borders and smart interfaces. 

## Interacting with projected elements

The operators hands are detected via the MediaPipe Hand Landmarker (see [this documentation](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)). The detection occurs in 2D, so we add depth information and compare positions with that of the projected elements. When closer than a certain threshold it is considered as an interaction. 

## Object detection

When static borders are created, a base image is collected containing the depthmap of the area. Upon request, the current depthmap is then compared with the original and if they are different, the status of the border becomes occupied. 

## Moving table

A tag is placed on the top-left corner of the table. The transformation between the corners of the tag and the corners of the table is computed. Based on this, when the table is detected for the first time, the original position of the table corners is saved. 

## Multiple projectors



## Multiple cameras

## Flow Chart