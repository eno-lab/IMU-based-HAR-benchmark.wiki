Welcome to the IMU-based-HAR Benchmark wiki!!

# Registered Performances

If you would like to register your benchmark results, please make [a new issue](https://github.com/eno-lab/IMU-based-HAR-benchmark/issues) with the "Benchmark result registration request" label with evidence, such as trained models and reports.

- [UCI HAR](comp.UCIHAR)
- [OPPORTUNITY](comp.OPPORTUNITY)
- [Daphnet](comp.Daphnet)
- [PAMAP2](comp.PAMAP2)
- [WISDM](comp.WISDM)
- [RealWorld](comp.RealWorld)
- [mHealth](comp.mHealth)
- [MIG HAR](comp.MIGHAR)
- [USC-HAD](comp.USC-HAD)
- [MotionSense](comp.MotionSense)

# Benchmark settings

| |UCI HAR|PAMAP2|OPPORTUNITY|Daphnet|
|:----|----:|----:|----:|----:|
|sampling rate| 50 Hz | 100 Hz | 30 Hz | 64 Hz | 
|segment length | 128 | 256 | 32 (iSPL: 90) | 192 |
|overlap | 50% | 50% | 50% | 50% |
|training set| the others | the others | the others | the others |
|validation set |7, 22 | 5 | S1-ADL1, S3-ADL3,Drill, S4-ADL4 | S02R02, S03R03, S05R01|
|test set |2,4,9,10,12,13,18,20,24 | 6 | S2-ADL2,Drill, S3-ADL1, S4-ADL5 | S02R01, S04R01, S05R02|
|split rule | subject-based | subject-based | trial-based | trial-based| 

| |WISDM|RealWorld|mHealth|MIG HAR|USC-HAD|
|:----|----:|----:|----:|----:|---:|
|sampling rate| 20 Hz | 50 Hz | 50 Hz | 100 Hz | 100 Hz |
|segment length | 64 | 128 | 128 | 256 | 256 |
|overlap | 50% | 50% | 50% | 50% | 50% |
|training set| the others | the others | the others | the others | the others |
|validation set |27-30| 10, 11| 5 | 9 | 3, 4 |
|test set | 31-36 | 12, 13 | 6 | 10, 11 | 1, 2|
|split rule | subject-based| subject-based | subject-based | subject-based | subject-based |

| |MotionSense|
|:----|----:|
|sampling rate| 50 Hz |
|segment length | 128 |
|overlap | 50% | 
|training set| the others | 
|validation set | 4-6 |
|test set | 1-3 | 
|split rule | subject-based |