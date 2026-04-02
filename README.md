# V-Block Machining Fixture Design

This project is intended to practice creating **engineering drawings**, specifying **GD&T** tolerances according to the ASME standard, practice calculating a simple **Tolerance Stack-up**, and exercise my brain designing a very simple, semi-realistic machining fixture bearing DfM best practices in mind, selecting appropriate materials etc.

# Design Objectives

- the workpiece is a simple stepped shaft. The operation involves machining a key seat for a parallel feather key acc. DIN 6885
  
- The goals of the fixture are:
  
  - ensure stability during milling operation
    
  - establish and maintain appropriate position of the shaft to achieve the tolerances specified in the drawing
    
- *Disclaimer:* I do realize that in real life a CNC machine would just establish the requisite position of the workpiece with a probe attachment, but this is for practice! 🔬 Let's pretend the machine being used is a rigid, non adjustable piece that performs a simple operation without the ability to change any settings 😉
  

## The Machined Workpiece

<img width="2481" height="1754" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/shaft.jpg" />


# Initial Concept

This is the initial concept that I'll basing the design upon. Let's go! *emoji*

<img width="1023" height="793" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/concept0.jpg" />



# Iteration 1

The initial fixture iteration featured a monolithic V-block with a stepped V-groove to support both shaft diameters simultaneously. My aim was to simplify the assembly and machine the entire V-block in a single process.

However, through tolerance stack-up analysis, I realized this creates an **overconstrained condition**. Even if both levels of the V-groove were machined in a Single-Setup tolerances would inevitably cause the shaft to tilt due to the fact that a **V-block amplifies diametrical tolerances**.

<img width="987" height="652" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/iter1a.jpg" />
<img width="1083" height="657" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/iter1b.jpg" />
<img width="871" height="737" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/iter1c.jpg" />

# Final Design

## Overview

### Interactive 3D Model
Click the image for a 3D Model preview 🙂

<a href="https://skfb.ly/pIoKF" target="_blank"><img width="464" height="411" alt="image" src="https://github.com/user-attachments/assets/9fd1ff34-04d6-4b43-b4d7-e7247bd1bcf5" /><a/>

To **eliminate the bending stresses** caused by the overconstrain of the initial design, I added an adjustable support to accommodate a **3-point mounting strategy**. The area being machined is rigidly located in by a precision V-block. The overhanging journal is supported by an **adjustable, threaded support**. To account for thread runout and ensure perfect seating, I designed the support with a **spherical contact pad**, 
guaranteeing a true single-point contact against the cylindrical workpiece. I also added a **locking jam-nut** to prevent the support from backing out under machining vibrations.

<img width="816" height="668" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/fixture3D.jpg" />
<img width="1120" height="928" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/render.jpg" />
<img width="3508" height="2481" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/asy_vBlockFixture.jpg" />

## Operation

The fixture positions the shaft in all 3 cardinal directions. A toggle clamp would hold the Shaft throughout the machining process

<img width="1120" height="786" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/assembly_movie.gif" />


## Tolerance Stack-up Analysis

In order to specify appropriate tolerances on the drawings I calculated the 1-D stack-up in the Z axis. After several attempts I arrived at satisfying tolerance values for the sensitive dimensions that allowed me to achieve the required `+/-0.1mm` depth tolerance of the Key Seat

<img width="908" height="1260" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/stackup.jpg" />


## Technical Documentation

Initially I considered making the V-block out of **Aluminium** to prevent damaging the 
workpiece. Ultimately however I decided on **Case Hardened Low-Alloy Steel** instead. In a milling environment, **steel chips can easily embed** into soft aluminum under 
clamping pressure, which would damage the fixture, lower its **positioning accuracy** and **scratch subsequent workpieces**. Because the target workpiece is itself made of durable steel, a smooth, hardened steel V-block offers the best balance of wear resistance, geometric stability, and workpiece protection.

<img width="3508" height="2481" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/basePlate.jpg" />
<img width="3508" height="2481" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/vBlock.jpg" />
<img width="1754" height="1241" alt="image" src="https://github.com/mgrzb451/GD-T_V-Block_Fixture/blob/main/assets/support.jpg" />
