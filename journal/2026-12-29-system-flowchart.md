# System Flowchart

**Date:** December 29, 2026  
**Artifact:** [Companion Drone system flowchart in Lucidchart](https://lucid.app/lucidchart/6252c8d1-ea7a-47fa-932d-3bb31f1a3e7e/edit)

![Companion Drone system flowchart](../images/system-flowchart.png)

I created this flowchart to map out the main control paths and what the drone should do in different situations.

The diagram currently covers:
- The wristband controller and its power switch.
- Phone Bluetooth control when the power switch is off.
- The control switch for choosing between following the wristband and responding to gestures.
- The flight controller and continuous safety monitoring.
- The AI assistant mode, which listens for commands and uses an AI API to respond.
- Safety responses for low battery, communication loss, and damage to the drone.

This is the planned system behavior, not a description of hardware that has already been built or tested. The flowchart is an early architecture reference and will need to be updated as the electronics, control logic, and safety behavior are implemented and tested.

**Source:** The editable original is kept in Lucidchart at the link above.
