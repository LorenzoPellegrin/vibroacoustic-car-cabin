# Vibroacoustic Analysis of a Car Cabin

University of Ferrara, January 2026. Tools: SolidWorks, Simcenter 3D (Nastran), WinFLAG.

**Report (in Italian): [Pellegrin_Analisi_Vibroacustica_Abitacolo.pdf](Pellegrin_Analisi_Vibroacustica_Abitacolo.pdf)**

## Method
1. Simplified CAD model of the air volume inside the cabin of a 2018 compact car, built in SolidWorks from measured dimensions, with seats and parcel shelf removed from the volume
2. Sound absorbing materials (seats, doors, roof, floor) modelled through their surface impedance, computed in WinFLAG with the Johnson-Champoux-Allard model
3. Acoustic modal analysis (SOL 103) on a 10-node tetrahedral mesh, with 6 elements per wavelength up to 600 Hz
4. Vibro-acoustic frequency response (SOL 108, 50-600 Hz, 1 Hz step) with a structural excitation on two steel plates representing the firewall
5. Sound pressure level at microphones placed at the four seat positions

## Results
- About 123 acoustic modes between 50 and 700 Hz, the first two axial modes at 88.3 Hz and 110.5 Hz
- Maximum sound pressure peak at about 388 Hz in the 50-600 Hz band
