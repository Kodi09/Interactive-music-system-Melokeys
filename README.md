# MeloKeys – Interactive Embedded Music System

MeloKeys is an interactive embedded music system designed to make music
learning intuitive and accessible through physical interaction, real-time
feedback, and recording/playback functionality.   
Access the demo: https://drive.google.com/file/d/17Q9M9DGQDtgiyhYUMwXYl5VW8oOsyIi0/view?usp=sharing

<img width="452" height="426" alt="Screenshot 2026-01-20 at 6 26 31 PM" src="https://github.com/user-attachments/assets/2c8a430a-8314-4249-a733-5002a1833d9a" />

## Overview
This project presents a user-centric musical interface that leverages multicore
processing on the Propeller Activity Board to handle input detection, audio
output, LED feedback, and display updates in parallel for responsive real-time
interaction. Users can play musical notes, record sequences, and replay
compositions, enabling hands-on learning and experimentation regardless of
musical background.  
The system integrates:
- Momentary push buttons mapped to musical notes
- Latching push buttons for recording and playback control
- LEDs for real-time visual feedback
- A speaker for audio output
- An LCD screen for system state and note display

A Zero PCB is used as an intermediary to organize wiring and improve system
integration and scalability.

## Operating Modes
- **Practice Mode:** Users can freely play notes with immediate audio and
  visual feedback.
- **Recording Mode:** Notes and durations are captured while displaying
  recording status on the LCD.
- **Playback Mode:** Recorded sequences are replayed with synchronized audio,
  LED indicators, and LCD updates.

A dedicated button enables recording of note sequences, while a separate playback
button replays the recorded audio with synchronized LED illumination and LCD
updates to visually indicate each note.

## Circuit Design
The hardware design connects all input, output, and feedback components to
the Propeller Activity Board via the Zero PCB, enabling clean wiring and
reliable real-time performance.

<img width="468" height="507" alt="Screenshot 2026-01-20 at 6 28 55 PM" src="https://github.com/user-attachments/assets/faf03b64-0fd2-4c3f-b91a-33ee6e0100a9" />

The system emphasizes simplicity, real-time responsiveness, and multimodal
feedback to enhance the music learning experience. To run the system, load the project file onto the Parallax Propeller Activity Board
using the SimpleIDE environment and run it directly on the board.


