# Project Wishlist & Design Goals

This document tracks the core architectural, mechanical, and electronics requirements for this custom 3D printer build. 

## Frame & Mechanical Architecture
- [ ] **Architecture:** Voron Trident R2 style kinematic layout
- [ ] **Extrusions:** Standard Misumi 2020 aluminum extrusions
- [ ] **Corner Fasteners:** 2020 aluminum extrusions utilizing blind joints for corner connections
- [ ] **Linear Motion:** MGN9 linear rails paired with MGN9H bearing blocks
- [ ] **Build Volume (X/Y):** Utilize a Salad Fork or Micron 180 build plate
- [ ] **Build Volume (Z):** Maximize Z travel to maintain a minimum of 180 mm
- [ ] **Full Bed Utilization:** Geometry designed to allow the active nozzle to reach and utilize 100% of the build plate
- [ ] **Over-Travel Clearance:** Allow the hotend assembly to travel past the edges of the build plate

## Toolchanging & Calibration
- [ ] **Toolchanger System:** Integrate the A4T-C toolchanger mechanism
- [ ] **Toolhead Clearance:** Accommodate a Voron Stealthchanger-style envelope/volume for toolheads
- [ ] **Front Dock Clearance:** Ensure the active hotend assembly clears all docked toolhead assemblies when positioned at the front of the build plate
- [ ] **Bed Leveling:** Integrate a Voron Tap-style nozzle probing/bed leveling feature
- [ ] **Nozzle Alignment:** Integrate a Sexball probe for automated nozzle-to-nozzle offset calibration

## Enclosure & Thermal Management
- [ ] **Chamber Heating:** Integrate an option for an active heated build chamber
- [ ] **Electronics & Stepper Cooling:** Solid skirting with integrated cooling fans dedicated to cooling the Z-axis stepper motors

## Electronics, UI & Ergonomics
- [ ] **CANbus Routing:** Integrate a CANbus distribution board at the rear top of the machine for easy access and clean routing to the sidepack
- [ ] **Display:** Support up to a 7" HDMI touch screen mounted on the sidepack, rotated into portrait orientation
- [ ] **Front Power Control:** Relocate the main power switch to the front of the machine for easy access
- [ ] **Emergency Stop:** Integrate an easily accessible physical Kill Switch on the front of the machine
- [ ] **Lighting:** Extensive internal LED lighting for clear chamber visibility