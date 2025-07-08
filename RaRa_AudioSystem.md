## Audio System - Phase 1

### Folder and Script Structure

```
[RaRa_AudioSystem]/
├── Scripts/
│   ├── AudioData/
│   │   ├── RaRa_AudioLibraryData.cs            # Data: Global definitions for all sound assets
│   │   └── RaRa_AudioProfile.cs                # Profile: Defines settings for individual sounds
│   ├── AudioRuntime/
│   │   ├── RaRa_AudioManager.cs                # Manager: Central entry point for system coordination
│   │   └── RaRa_AudioPlaybackSystem.cs         # System: Handles playback logic using pooled AudioSources
│   ├── AudioUtils/
│   │   └── RaRa_AudioRandomizationUtility.cs   # Utility: Tools for pitch/volume randomization, clip selection
├── Scriptable Objects/
│   └── [Instances of AudioProfile and LibraryData SO .Asset files]
├── Editor/
│   └── RaRa_AudioLibraryEditorWindow.cs        # EditorWindow: Custom UI for managing sound assets and previewing clips
```

---

### Script Responsibilities Table

| Script Name                     | Type         | Responsibility                                                                  |
| ------------------------------- | ------------ | ------------------------------------------------------------------------------- |
| RaRa\_AudioLibraryData          | Data         | Central library of all audio clips, grouped by type (SFX, UI, Music, etc.)      |
| RaRa\_AudioProfile              | Profile      | Per-sound or per-group settings (loop, pitch, spatial blend, mixer group, etc.) |
| RaRa\_AudioManager              | Manager      | Entry point for system; routes play requests and manages lifecycle integration  |
| RaRa\_AudioPlaybackSystem       | System       | Handles sound playback, pooling of AudioSources, and object-based attachment    |
| RaRa\_AudioRandomizationUtility | Utility      | Applies pitch/volume variance; random clip selection if multiple are provided   |
| RaRa\_AudioLibraryEditorWindow  | EditorWindow | Editor UI for configuring and previewing sound profiles in the Unity editor     |

---

### Phase 1 Responsibilities Overview

- Load and expose categorized audio data to designers
- Allow designers to configure playback properties per sound (SO-based)
- Preview audio in-editor with proper metadata and grouping
- Play one-shots and loops at runtime from a game object
- Pool and reuse AudioSources efficiently
- Randomize pitch/volume for variation
- Route sounds through the proper audio mixer groups
- Support runtime volume controls by category (Music, SFX, UI, etc.)
- Integrate with player preferences for adjusting volume levels

---

### Likely Methods to Introduce

```csharp
    // Plays a one-shot sound attached to a GameObject (e.g., footsteps, UI clicks)
    public void PlayOneShot(RaRa_AudioProfile profile, Transform source) { }

    // Plays a one-shot sound with manual volume and pitch overrides (e.g., randomized or unique playback)
    public void PlayOneShot(RaRa_AudioProfile profile, Transform source, float volume, float pitch) { }

    // Plays a one-shot sound at a specific world position (e.g., explosion, environment sounds)
    public void PlayOneShotAtPosition(RaRa_AudioProfile profile, Vector3 position) { }

    // Plays a looping sound attached to a GameObject (e.g., water rippling, wind)
    public AudioSource PlayLoop(RaRa_AudioProfile profile, Transform source) { return null; }

    // Stops a looping sound manually (e.g., Rune gate turned off, fire extinguished)
    public void StopLoop(AudioSource source) { }

    // Sets the volume for a specific audio category (e.g., Music, SFX, UI)
    public void SetCategoryVolume(AudioCategory category, float volume) { }

    // Gets the current volume level for a specific audio category
    public float GetCategoryVolume(AudioCategory category) { return 1f; }

    // Applies user-defined audio preferences at runtime (loaded from saved data)
    public void ApplyUserAudioSettings(AudioUserPreferences preferences) { }

    // Checks whether a sound is currently playing (blocking repeat requests)
    public bool IsPlaying(RaRa_AudioProfile profile) { return false; }

    // Fades out an AudioSource over a defined duration
    public void FadeOut(AudioSource source, float duration) { }
```

### System Flowchart (Phase 1)

```mermaid
flowchart TD
    A["RaRa_AudioLibraryData.cs"]
    B["RaRa_AudioProfile.cs"]
    C["RaRa_AudioManager.cs"]
    D["RaRa_AudioPlaybackSystem.cs"]
    E["RaRa_AudioRandomizationUtility.cs"]
    F["RaRa_AudioLibraryEditorWindow.cs"]
    G["AudioSource on GameObject"]
    H["Unity AudioMixerGroup"]
    I["User Settings / Preferences"]

    A --> D
    B --> A
    D --> E
    D --> G
    C --> D
    C --> I
    D --> H
    F --> B
```

---

### Phase 2 and 3 Feature Roadmap

#### Phase 2 – Feature Expansion

- Tag or flag sounds for specific use cases (e.g., "Footstep", "Impact")
- Handle random clip selection from groups
- Allow designers to script audio logic via custom events or triggers
- Detect when a sound has finished playing and trigger callbacks
- Interrupt or fade out currently playing sounds
- Detect and handle overlapping sounds (spam prevention)
- Mark specific sounds as non-interruptible or high priority
- Save/load user preferences for volume categories

#### Phase 3 – Polishing & Advanced Features

- Apply audio mixer snapshot transitions (e.g., pause menu, low health)
- Trigger contextual sounds based on gameplay states (e.g., danger, stealth)
- Play grouped sound sets with spacing (e.g., creature vocalizations)
- Provide in-game debug mode to visualize active and playing sounds


```

### SO Contents
- Name
- Audio Type (Single, Conditional, Array)
- Subcategory (SFX, Music, UI, Character?)
- Bool Loopable
- References
   - 1 file for single
   - 3 files for a conditional (On Hit, On Destroy, On Drop)
   - 12 files for an array (Footseteps on multiple surfaces
- Effects (need to R&D but not worth if too expensive)
   - Bass
   - Mid
   - Treble
   - Reverb
   - Bit Crunch
- Global Values
   - Volume
   - Spatial Fall Off Profile (prob from 3 prefabs we make)
- Designer Notes (Notes from intial designer on ingestion - further feedback notes from Rob for changes)

Audio Stuff from Corin
Music Tracks being loopable for main soundtrak having multi layer options (Intensity 1, 2, 3)
Music Tracks having a cue-in for first time that is not repeated on subsequent loops
Therefore for music type audio we need to have a re-orderable list/array to hold the references and a separate referance for the cue-in audio track 
