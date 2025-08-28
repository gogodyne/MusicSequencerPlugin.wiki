# Music Sequencer

[<img src="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/ClassThumbnail.svg" width="75" align="right">](https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/ClassThumbnail.svg)

Dynamic Multitrack Loop Player Plugin for Unreal Engine 5.5, 5.6

## What the Music Sequencer Does for You

The **Music Sequencer** is like a robot DJ. You create a **Song** asset, arrange your loop files into **Sequences**, and at runtime the **Music Sequencer** will play them seamlessly, all aligned to bar boundaries.

A **Sequence** can play in order, randomized, or jump around. A **Track** can be set to fade in or out. **Tracks** can be played together and crossfaded. You have unlimited **Tracks** and **Sequences**.

You trigger **Scenes** at runtime to change which **Sequences** are playing.

*   **BeginSong** and **FinishSong** to start or end a **Song**
*   **TriggerScene** to start or stop **Sequences**

## Features

*   _Quartz Clock_ and _MetaSounds_: for synchronized and seamless playback.
*   **Song** asset: configure your **Songs** with the custom _Graph Editor_.
*   _GameplayTag_ support: an alternative to using references to **Songs** or the names of **Scenes**.
*   **Music Sequencer Subsystem**: control all your **Songs** from anywhere at any time.
*   Events: with _Event Binding_, your game or application can react to beats and changes in the **Song**.

## Documentation

[https://github.com/gogodyne/MusicSequencerPlugin/wiki](https://github.com/gogodyne/MusicSequencerPlugin/wiki)

## Issues, Reporting, and Feature Requests

[https://github.com/gogodyne/MusicSequencerPlugin/issues](https://github.com/gogodyne/MusicSequencerPlugin/issues)
