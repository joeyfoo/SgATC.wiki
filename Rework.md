# SgATC Rework

This page documents the planned design for a complete rewrite of SgATC. 

## Changes 

List of changes in design and implementation compared to current SgATC.

* Move hard-coded values out to a config file, to allow the plugin to be used in a more versatile way.
* Include support for customising ATO braking curve and aggressiveness
* Use `Track.Section` instead of beacons for tracking Maximum Safety Speed.
* Stopping positions should be provided to the train at the start of the route through beacons.

## Feature wishlist

A list of features that would be nice to have in the final product. 

* ATO low adhesion mode/alternate braking profile switchable on demand
* Simulation of STARiS route map and displays

## Devices

* Mode Selector
    * Handle switching and blocking of changes between operating modes 
* Train Locator
    * Keep track of train location
    * Possibly implement drift/introduce random inaccuracies to train location, affecting other functions like ATO stopping
    * Vehicle Location Beacon every 25 meters?
* Passenger Information
    * Handle destination and next station state
    * Provide plugin states for simulating scrolling text and map
* ATP
    * Calculating current Maximum Safety Speed from section info and decel rate
    * Speed enforcement
* ATO
    * Calculating target speed 
    * Handle state machine that will manage ATO acceleration and braking
* Door Interlock
    * Lock/unlock door based on berthing status
* Optional feature: Beacon at the start of the track to enable interlock
