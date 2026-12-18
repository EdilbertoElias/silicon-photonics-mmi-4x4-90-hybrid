# 4x4 MMI 90° Optical Hybrid (Silicon Photonics)

Final project of the photonics training: a 4x4 multimode interferometer used as a 90° optical hybrid, the component that mixes signal and local oscillator in a coherent receiver. Silicon core (n = 3.476) in SiO2 (n = 1.444), around 1550 nm.

Part of my silicon photonics training at the Federal University of Campina Grande (UFCG), in the LIHM lab with VIRTUS-CC, 2024–2025. Simulations use the Ansys Lumerical Python API (`lumapi`), so a Lumerical license is needed to run them. Notebook comments and plot titles are in Portuguese.

## Files

- `MMI_MODE.ipynb` (EME): builds the MMI with tapered ports, checks convergence on the number of modes, sweeps the taper length and the MMI length, then sweeps wavelength and plots transmission, imbalance, insertion loss, the phase shift between output 5 and outputs 6, 7 and 8, and the phase error.
- `MMI_FDTD.ipynb` (FDTD): checks the final design: field profile, transmission, imbalance, insertion loss and phase difference.
- `MMI_SIMULACAO - EME.lms` and `FSimulacao MMI - FDTD.fsp`: the Lumerical project files.
- `Multimode_Inteferometer__MMI__4x4_90__hybrid.pdf`: write-up of the design.
- `Projeto Final - Apresentação.pdf`: final presentation.
