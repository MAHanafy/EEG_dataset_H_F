# Hands + Feet Motor Imagery EEG Dataset

## Data format
- [0-15]: OpenBCI Cyton data, 16 channels, in counts, unfiltered (refer to https://docs.openbci.com/Cyton/CytonDataFormat/ to convert counts to proper units.).
- [16-19]: Noraxon EMG data, 4 channels.
- [20-21]: Joystick data, 2 channels, -1 to 1.
- [22]: Vernier hand dynamometer data, 1 channel, in Newtons.
- [23-27]: Features, 5 values, used to store miscellaneous features during different experiments (example: target, cue, force).
- [28]: Timestamp, 1 float64, monotonic.

## About miscellaneous features
- In the current experiment (EXP3), feature 0 (at index 23) is used to store the label of the motor imagery task. This can be 1 = LEFT HAND, 2 = RIGHT HAND, 3 = LEFT FOOT, 4 = RIGHT FOOT.
- Feature 1 (at index 24) is used to store the current phase of the experiment. This can be 0 = PLANNING, 1 = TASK, 2 = RESTING.
- Noraxon EMG, Joystick, and Hand Dynamometer data are not recorded in this experiment, so their values are all zeros.
- The timestamp is monotonic, not UNIX time.

## Citation
If you use this dataset, please cite:

M. A. Hanafy, S. Yusufjonov, P. SharafianArdakani, D. Yusufjonov, M. M. Rayguru, and D. O. Popa, "A Dual-Validation Framework for Temporal Robustness Assessment in Brain-Computer Interfaces for Motor Imagery," Technologies, vol. 13, no. 12, art. 595, 2025. https://doi.org/10.3390/technologies13120595

Analysis code: https://github.com/MAHanafy/Motor_Imagery_WS_CS_P
