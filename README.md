# EMG mouse in 3D

A full Blender model of our five-channel muscle-controlled mouse: three breadboards, an Arduino Leonardo, the +/-12 V supply, a laptop, and a person wearing the electrodes with every lead connected. Everything is at true scale, and every component sits in the hole it uses in the real layout. The repo also holds the signals, control and Monte Carlo work behind the circuit, with animations.

![The complete setup](renders/01_setup.png)

![Camera flight from the bench to the shoulder](renders/flythrough.gif)

[Fly-through video](renders/flythrough.mp4)

| | |
|---|---|
| ![Bench from above](renders/02_bench_top.png) | ![Boards](renders/08_boards_low.png) |
| ![Arduino Leonardo](renders/05_leonardo.png) | ![Supply module](renders/07_power_module.png) |
| ![Inner forearm electrodes](renders/10_forearm.png) | ![Outer arm electrodes](renders/14_outer_arm.png) |
| ![Shoulder electrodes](renders/15_shoulder.png) | ![Triceps electrodes](renders/16_triceps.png) |

## What is connected where

Hole names are the ones printed on the board. Columns count up from right to left.

| Pin | Action | Muscle (left arm) | Board | Electrodes in | Output |
|---|---|---|---|---|---|
| A0 | click | biceps | 1 | h34, h35 | e23 |
| A1 | right | inner forearm | 2 | h55, h56 | f12 |
| A2 | left | outer forearm | 2 | h47, h48 | e12 |
| A3 | up | side of shoulder | 3 | h55, h56 | f12 |
| A4 | down | triceps | 3 | h47, h48 | e12 |

- Reference electrode (driven right leg output): bony point of the elbow, board 1 hole j48.
- Supply into board 1: +12 V at e59, 0 V on the top outer rail at column 59, -12 V at f59.
- Arduino GND: top outer rail of board 1, column 19.
- D2 to GND on the Leonardo is the arming link.

Board 1 carries one channel plus the driven right leg stage. Boards 2 and 3 carry two channels each.

![Board 1](renders/11_B1_top.png)
![Board 2](renders/12_B2_top.png)
![Board 3](renders/13_B3_top.png)

## Wiring check

`data/check_layout.py` traces every strip, rail and jumper in the model and compares the result with the circuit net list.

```
python3 data/check_layout.py
```

Result: 129 nets, 486 pins, 0 opens, 0 shorts, and no hole used twice. This checks the drawing against the net list. It is not a measurement of the physical boards.

## Where the model differs from the bench

- The lab bench had four boards on the table. This model is the tidy version: three boards, 1 + 2 + 2 channels. Which channel goes to which board is therefore a choice made for this model, except A2 on board 2.
- Wires are laid straight and flat. The hand-built boards were messier.
- The supply module was sized from a photo, so its outline is approximate.
- The person is a generic anatomical figure, not a portrait. Lead lengths and the laptop screen are illustrative.
- The series resistors that the design puts in the electrode leads (R1 and R2 on each channel, R15 on the reference) are not drawn. They are part of the circuit and must be fitted.

## Signals and systems

Each channel turns a millivolt muscle signal into a slow voltage the Arduino can read. All results here are simulation, with the values and assumptions listed in [`analysis/`](analysis/README.md).

![One squeeze travelling through the channel](analysis/animations/01_signal_path.gif)

| Stage | Job | Numbers |
|---|---|---|
| Lead resistors and C10 | keep radio pickup out | -3 dB at 882 Hz |
| INA129 in-amp | amplify the difference between two electrodes | x 5.94 |
| Gain stage | remove DC, amplify | x 13.2, 17.5 to 603 Hz |
| Low-pass | cut above the EMG band | x 12, 547 Hz, Q 0.92 |
| Rectifier and envelope | turn the burst into a level | 2 x abs(x), 3.6 Hz |
| Arduino | read, smooth, pick the strongest muscle | 100 times a second, 120 ms |

Overall gain is 920 at 100 Hz, with a passband from 17 to 486 Hz.

| | |
|---|---|
| ![Bode plot](analysis/figures/01_stage_bode.png) | ![Poles and zeros](analysis/figures/02_poles_zeros.png) |
| ![Spectrum](analysis/figures/05_spectrum.png) | ![Sampling and z-plane](analysis/figures/06_sampling_zplane.png) |

Five muscles, one after another, through the simulated final firmware:

![Five muscles moving the cursor](analysis/animations/04_five_muscles_cursor.gif)

The firmware smoothing, drawn as a convolution:

![Smoothing as a convolution](analysis/animations/05_smoothing_convolution.gif)

More: [impulse and step](analysis/figures/03_impulse_step.png), [every stage of a squeeze](analysis/figures/04_burst_every_stage.png), [five muscles to cursor](analysis/figures/07_five_muscles_to_cursor.png).

## Control

![Five-channel system](analysis/simulink/five_channels.png)

![One EMG channel](analysis/simulink/emg_channel.png)

![Final firmware, one channel](analysis/simulink/firmware_channel.png)

**Driven right leg.** The reference electrode is part of a feedback loop that pushes mains pickup off the body. With assumed body values it lowers the 50 Hz body voltage about 14 times, with a phase margin of 37 degrees. The gain could rise 16 times before it oscillates.

![Driven right leg diagram](analysis/simulink/drl_loop.png)

![Raising the gain until the loop oscillates](analysis/animations/03_driven_right_leg_gain.gif)

| | |
|---|---|
| ![Loop gain and phase margin](analysis/figures/10_drl_loop_gain.png) | ![Mains on the body](analysis/figures/11_drl_mains_on_body.png) |

**The user is a loop too.** They see the cursor, react, and squeeze. The lags add up to about 0.48 s with an assumed reaction time, so a user who reacts too hard makes the cursor swing at about 0.5 Hz.

![User in the loop](analysis/simulink/system_loop.png)

![Reacting harder and harder](analysis/animations/06_user_in_the_loop.gif)

## Monte Carlo

10,000 channels, with every part drawn at random inside its tolerance:

![Monte Carlo builds piling up](analysis/animations/02_monte_carlo.gif)

| Result | Nominal | 99 % of builds |
|---|---|---|
| Gain at 100 Hz | 920 | 891 to 949 |
| Low corner | 16.8 Hz | 15.2 to 18.6 Hz |
| High corner | 486 Hz | 455 to 516 Hz |
| Envelope corner | 3.62 Hz | 3.28 to 4.02 Hz |

- C1 sets the low corner almost alone. C4 and C2 set the high corner.
- In a set of five channels, the strongest is less than 6.3 % above the weakest in 95 % of sets.
- The driven right leg stayed stable in all 10,000 random loops. The lowest phase margin was 18 degrees.

| | |
|---|---|
| ![Histograms](analysis/figures/21_mc_histograms.png) | ![Sensitivity](analysis/figures/22_mc_sensitivity.png) |
| ![Channel matching](analysis/figures/23_mc_channel_match.png) | ![Driven right leg stability](analysis/figures/24_mc_drl_stability.png) |

## Open or rebuild it

Open `models/emg_mouse.blend` in Blender 5.2 or later. Cameras are named after the images in `renders/`.

```
blender -b --factory-startup -P blender/build_scene.py
blender -b models/emg_mouse.blend -P blender/render.py -- --only 01 --scale 50
blender -b models/emg_mouse.blend -P blender/flythrough.py -- --out frames
```

| Folder | Contents |
|---|---|
| `data/` | hole-by-hole layout, net list, electrode positions, wiring check |
| `blender/` | scripts that build the boards, parts, person and cameras |
| `models/` | the finished scene and the upper-body skin mesh |
| `textures/` | Leonardo board art and laptop screen |
| `renders/` | finished images and the fly-through |
| `analysis/` | circuit simulation, signals and systems, control, Monte Carlo, animations |

`blender/extract_body.py` is only needed to regenerate the skin mesh, and requires the Z-Anatomy `Startup.blend`.

## Safety

This is a picture of a student project, not a medical device or a build guide for one. With electrodes on a person, run the whole system from batteries, keep the laptop unplugged, and connect no bench instruments.

## Credits

Circuit designed by Paing and team.

AI use: the firmware, the simulation scripts and the 3D scripts were written with help from Claude (Anthropic).

The body mesh comes from [Z-Anatomy](https://www.z-anatomy.com), which is based on [BodyParts3D](https://lifesciencedb.jp/bp3d/) (The Database Center for Life Science). It is licensed CC BY-SA 4.0 and was modified here: welded, posed, and given clothes, hair and materials. The files in `models/` and `renders/` that contain it are shared under the same licence. See `LICENSE-models.md`.

Arduino and Leonardo are trademarks of Arduino. The board is drawn here for illustration only.
