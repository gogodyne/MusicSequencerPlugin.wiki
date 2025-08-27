## Binding to Events

<a href="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSongBind.png">
<img src="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSongBind.png" width="300" align="right">
</a>

There are multiple event types to subscribe to.

*   **Song** Beats, which includes the bar number
*   **Track** Audio Level, for all **Tracks**
*   **Track** Play State, such as fading in and out

Events bound to a **Song** reference will report from that **Song**.

<a href="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSubsystemBind.png">
<img src="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSubsystemBind.png" width="300" align="right">
</a>

Events bound using the **Music Sequencer Subsystem** will report from all **Songs**.
