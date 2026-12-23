# Hands + Feet Motor Imagery EEG Dataset

EEG recordings of people imagining movements of the left hand, right hand, left foot and right foot. The dataset goes with our 2025 paper in *Technologies* (see [Citation](#citation)).

| | |
|---|---|
| Participants | 6 healthy adults (`SUBJECT1`, `SUBJECT3` to `SUBJECT7`) |
| Sessions | 3 per participant, 1 to 2 days apart |
| Trials | 40 per session, 10 for each task, in random order |
| Trial timing | 2 s planning, 2 s motor imagery, 2 s rest |
| EEG | 16 channels at 125 Hz, OpenBCI Cyton + Daisy |
| Files | 18 `.npz` files, about 7 MB each, in `Data_Collector/data_renamed` |

File names follow `EXP3_SUBJECT<n>_Training_<session>_IMAGERY.npz`.

## Load one session

```python
import numpy as np

path = "Data_Collector/data_renamed/EXP3_SUBJECT1_Training_1_IMAGERY.npz"
data = np.load(path)["data"]                 # samples x 29 columns

scale = 4.5 / 24 / (2**23 - 1) * 1e6         # OpenBCI counts to microvolts
eeg = data[:, :16] * scale                   # 16 EEG channels
label = data[:, 23]                          # 1 to 4, see below
phase = data[:, 24]                          # 0 planning, 1 task, 2 resting

# First sample of every motor imagery window
starts = np.flatnonzero(np.diff((phase == 1).astype(int)) == 1) + 1
trials = np.stack([eeg[s:s + 240] for s in starts])   # trials x samples x channels
labels = label[starts].astype(int)

print(trials.shape, np.bincount(labels)[1:])          # (40, 240, 16) [10 10 10 10]
```

The EEG is unfiltered, so filter it before you use it. Most toolboxes, MNE-Python included, expect trials x channels x samples: use `trials.transpose(0, 2, 1)`.

## Data format
- [0-15]: OpenBCI Cyton data, 16 channels, in counts, unfiltered (refer to https://docs.openbci.com/Cyton/CytonDataFormat/ to convert counts to proper units.).
- [16-19]: Noraxon EMG data, 4 channels.
- [20-21]: Joystick data, 2 channels, -1 to 1.
- [22]: Vernier hand dynamometer data, 1 channel, in Newtons.
- [23-27]: Features, 5 values, used to store miscellaneous features during different experiments (example: target, cue, force).
- [28]: Timestamp, 1 float64, monotonic, in nanoseconds.

## About miscellaneous features
- In the current experiment (EXP3), feature 0 (at index 23) is used to store the label of the motor imagery task. This can be 1 = LEFT HAND, 2 = RIGHT HAND, 3 = LEFT FOOT, 4 = RIGHT FOOT.
- Feature 1 (at index 24) is used to store the current phase of the experiment. This can be 0 = PLANNING, 1 = TASK, 2 = RESTING.
- Noraxon EMG, Joystick, and Hand Dynamometer data are not recorded in this experiment, so their values are all zeros.
- The timestamp is monotonic, not UNIX time, and is in nanoseconds.

## Citation
If you use this dataset, please cite:

M. A. Hanafy, S. Yusufjonov, P. SharafianArdakani, D. Yusufjonov, M. M. Rayguru, and D. O. Popa, "A Dual-Validation Framework for Temporal Robustness Assessment in Brain-Computer Interfaces for Motor Imagery," Technologies, vol. 13, no. 12, art. 595, 2025. https://doi.org/10.3390/technologies13120595

Analysis code: https://github.com/MAHanafy/Motor_Imagery_WS_CS_P
