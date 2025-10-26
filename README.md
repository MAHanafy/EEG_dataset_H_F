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