## Music Sequencer Subsystem

The **Music Sequencer Subsystem** provides access to all **Song** _Assets_ at runtime. It is derived from _GameInstanceSubsystem_, which makes it available from when the game or application starts until it closes. Calling the function **`ApplyGameplayTag(...)`** will apply a single _GameplayTag_ to all **Songs**.

<a href="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSubsystemGameplayTag.png">
<img src="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSubsystemGameplayTag.png" width="300" align="right">
</a>

### GameplayTags

Using _[GameplayTags](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-tags-in-unreal-engine)_ will give you control without needing a **Song** reference or **Scene** name. NOTE: a **Song** _Asset_ must be cooked into a build in order to be found by the Music Sequencer Subsystem.

Applying GameplayTags is an Interface, which is supported by both the **Music Sequencer Subsystem** and **Song**. You can choose to call **`ApplyGameplayTag(...)`** using either a **Song** reference, or the **Music Sequencer Subsystem**.

<a href="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSongGameplayTag.png">
<img src="https://github.com/gogodyne/MusicSequencerPlugin/blob/main/docs/img/BPGraphSongGameplayTag.png" width="300" align="right">
</a>

The _GameplayTags_ that control **Songs** are set in **Song** _Properties_ and **Scene** _Properties_, found in the **Details Tab**.

#### **Song** _GameplayTags_

*   **BeginSongTags**
*   **FinishSongTags**
*   **KillSongTags**

#### **Scene** _GameplayTags_

*   **TriggerSceneTags**

### Accessing the Music Sequencer Subsystem

#### Blueprint

To add a **Music Sequencer Subsystem** _Blueprint Node_:

*   Right-click the _Blueprint Graph_ background
*   Search for "MusicSequencerSubsystem"
*   Select "Get MusicSequencerSubsystem"

#### C++

To get the **Music Sequencer Subsystem** in C++:

*   Through the _GameInstance_

```
UGameInstance* GameInstance = ...;
UMusicSequencerSubsystem* Subsystem = GameInstance->GetSubsystem<UMusicSequencerSubsystem>();
```

*   Through the static function

```
UWorld* World = ...;
UMusicSequencerSubsystem* Subsystem = UMusicSequencerSubsystem::Get(World);
```