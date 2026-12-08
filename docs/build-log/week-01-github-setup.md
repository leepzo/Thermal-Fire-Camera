# Week 01 <Defining goals, problem statement, and steps to get there>

**Date:** 2026-12-06  **Hours this week:** 3

## Goal for this week

* Define the goals for the project
* Define the problem statement and brainstorm how to achieve it
* List the materials and the main overall steps of the project

## What I did

* Set up GitHub and learn how to track data for this project, published repo.
* Problem statement (v1): Things like smoke detectors and sprinkler systems have sensors that run and check the air/smoke coming into them to activate their systems for dangerous thermal readings.  A camera that can patrol and directly define where this dangerous thermal reading is coming from could detect the danger way before the smoke gets to the ceiling. This will be done by designing and coding a motorized thermal camera system that can track and log thermal readings that are well above the compared environment the camera is currently in.
Goals:
* The camera can use its currents environment temp and look for objects emitting anything 15 degrees Celsius above normal environment temperature.
* The camera has a working roaming mode where it can look around freely on its own doing a full revolution in about a minute or two
* When the camera detects two or more dangerous hot spots, it uses numerical analysis to aim at the point between them so they all stay in the same frame. If they can't all fit, it follows the most dangerous one.
* The camera successfully pings (LED turns on) and logs the data



## What broke (and how I fixed it)

\-The budget: The budget was meant to be less then what was planned, Pi prices nearly doubled because of a memory shortage.  The fix reassessed how much memory is really needed and picked the 2GB option.

## What I learned

* The main difference between using a Pi and a Arduino, understanding why they are similar but which one would be better for this specific job.

## Next step

Order parts before price spike.

