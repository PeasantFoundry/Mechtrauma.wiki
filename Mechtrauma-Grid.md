# Game Mechanic: AC Voltage Phase

**Gameplay:** 
The phase controls are only available and visible on an AC generation device. When you open the UI, you can see the phase alignment as a super-simplified oscilloscope view of two sine waves showing sync status, one sine wave is the generator, the other is the grid the generator is connected to. 

Frequency is controlled by turbine RPM and phase sync movement is caused by two frequencies being different. So phase sync is actually super simple. You increase or decrease the RPM VERY SLIGHTLY and the generator's phase sine wave will slowly start to move. Once the sine waves overlap, you change the generator RPM back to normal and it stays that way.

Then they close the circuit and the generator is connected (aka, PowerOutput != 0)!

**Technical:**
There is a grid-level "global" NetVar<float> that stores the phase of the grid. Each generator in Mechtrauma will check and compare their phase variable versus the global and can just do a very simple Math.Sin()/Math.Cos() of globalPhase - localPhase to adjust their power output to the grid.

The display of the sine waves is just two transprent PNG GUIImages that we just move their position with a filter. 


**Compatibility:**
Vanilla generators will not be aware of this and so will just ignore this mechanic altogether so it's vanilla compatible.
