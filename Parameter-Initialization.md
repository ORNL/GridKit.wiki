# Parameter Initialization and Time Scale Interoperability

This guide is intended as an informal place to discuss, document, and share how to represent and transform power system models over varying time scales.

## Power Flow $\rightarrow$ Phasor Dynamics

### GridKit Approach

In development.

### PowerWorld Approach
The dialogues shown below are some of the options PowerWorld exposes when transferring a power flow state to a phasor dynamics model.

<img width="1051" height="467" alt="image" src="https://github.com/user-attachments/assets/cea62dd5-fb50-4622-aa75-4f6d7baa2a59" />

#### Load & Shunt Models

Near nominal voltage magnitude and frequency are often modeled as constant impedances at the terminating bus.

<img width="667" height="355" alt="image" src="https://github.com/user-attachments/assets/5a255c6c-fb80-4c6f-97ce-a770954239cb" />


#### Transformer Models

Information on phase and tap controls

#### QV Limits

## Phasor Dynamics $\rightarrow$ Power Flow 

The dialogue shown below is some of the options PowerWorld exposes when transferring a phasor dynamics state to its corresponding power flow model.

<img width="946" height="454" alt="image" src="https://github.com/user-attachments/assets/daf7fdf9-c065-4fcb-8869-155fcbb3e114" />


## Phasor Dynamics $\rightarrow$ EMT

Effective EMT modeling requires some *a priori* engineering judgment based on the temporal & spatial scale of the problem.

### GridKit Approach

#### Line Geometry

- Unsymmetrical & Symmetrical Components

#### Frequency Dependence

Often approximated, especially when empirical data are missing.

#### Propagation Delay

The delay in TEM propagation can be approximated algebraically for short transmission lines or at low frequencies.

