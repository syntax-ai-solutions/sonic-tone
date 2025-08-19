# Naad Java Port - Technical Specifications

## System Architecture

### Package Structure
```
in.oormi.naad/
├── core/
│   ├── Composition.java
│   ├── Loop.java
│   ├── Bol.java
│   └── Sequence.java
├── audio/
│   ├── BolPlayer.java
│   ├── AudioMixer.java
│   ├── TempoController.java
│   └── WaveRenderer.java
├── ui/
│   ├── MainWindow.java
│   ├── CompositionGrid.java
│   ├── WaveformViewer.java
│   └── ControlPanel.java
├── io/
│   ├── CompositionFileHandler.java
│   ├── LoopFileHandler.java
│   └── SettingsManager.java
└── utils/
    ├── Constants.java
    ├── AudioUtils.java
    └── FileUtils.java
```

## Core Classes Design

### 1. Bol (Audio Sample)
```java
public class Bol {
    private String name;          // e.g., "Dha", "Tin"
    private String filePath;      // Path to WAV file
    private AudioFormat format;   // Audio format info
    private byte[] audioData;     // Loaded audio data
    private List<String> variants; // Different samples for same bol
    
    public void load();
    public void play();
    public void playVariant(int variantIndex);
    public boolean isLoaded();
}
```

### 2. Loop (Rhythmic Pattern)
```java
public class Loop {
    private String name;
    private int beats;            // Number of beats in loop
    private int tempo;            // BPM
    private List<BolPosition> bols; // Bol positions in the loop
    private Map<String, Object> properties;
    
    public void addBol(String bolName, int position);
    public void removeBol(int position);
    public List<BolPosition> getSequence();
    public void setTempo(int bpm);
}
```

### 3. Composition (Collection of Loops)
```java
public class Composition {
    private String name;
    private String composer;
    private String notes;
    private List<Loop> loops;
    private int[] loopSequence;   // Order of loop playback
    private Map<String, Object> metadata;
    
    public void addLoop(Loop loop);
    public void removeLoop(int index);
    public void setLoopSequence(int[] sequence);
    public void autoCompose();
}
```

### 4. BolPlayer (Audio Engine)
```java
public class BolPlayer {
    private Map<String, Clip> loadedBols;
    private Mixer mixer;
    private AudioFormat targetFormat;
    private boolean isPlaying;
    
    public void loadBol(String name, String filePath);
    public void playBol(String name);
    public void playBolWithDelay(String name, int delayMs);
    public void stopAll();
    public void setVolume(float volume);
}
```

### 5. AudioMixer (Simultaneous Playback)
```java
public class AudioMixer {
    private List<SourceDataLine> activeLines;
    private AudioFormat mixingFormat;
    private boolean isActive;
    
    public void addAudioSource(AudioInputStream stream);
    public void mixAndPlay();
    public void stop();
    public void setTempo(int bpm);
}
```

## Audio System Design

### Audio Processing Flow
```
WAV Files → Bol Objects → BolPlayer → AudioMixer → Output Device
                ↓
           Tempo Control → Timer Events → Sequence Player
```

### Key Audio Requirements
- **Sample Rate**: Support 44.1kHz, 22kHz, 11kHz
- **Bit Depth**: 16-bit preferred
- **Channels**: Mono/Stereo support
- **Format**: WAV files primarily
- **Latency**: <50ms for responsive playback
- **Concurrent Playback**: Support 20+ simultaneous sounds

## User Interface Design

### Main Window Layout
```
┌─────────────────────────────────────────────────────┐
│ Menu Bar: File | Edit | View | Bols | Loop | Help   │
├─────────────────────────────────────────────────────┤
│ Toolbar: Play | Stop | Tempo | Record              │
├───────────────────┬─────────────────────────────────┤
│                   │                                 │
│  Bol Selection    │    Composition Grid             │
│  Panel            │                                 │
│                   │    ┌─┬─┬─┬─┬─┬─┬─┬─┐             │
│  □ Dha           │    │D│ │T│ │ │D│ │T│             │
│  □ Dhin          │    ├─┼─┼─┼─┼─┼─┼─┼─┤             │
│  □ Ta            │    │ │G│i│ │G│i│ │ │             │
│  □ Tin           │    └─┴─┴─┴─┴─┴─┴─┴─┘             │
│  □ Ge            │                                 │
│                   │                                 │
├───────────────────┼─────────────────────────────────┤
│                   │                                 │
│  Control Panel    │    Waveform Display            │
│                   │                                 │
│  Tempo: [====|====]                                │
│  Variation: [==|===]                               │
│  □ Sam Beat      │    ~~~~~~~~~~~~~~~~              │
│  □ Randomize     │                                 │
│                   │                                 │
└───────────────────┴─────────────────────────────────┘
```

### UI Components Specification

#### CompositionGrid
- Custom JPanel with grid layout
- Cells represent time positions
- Click to place/remove Bols
- Drag and drop support
- Visual indicators for beat divisions
- Color coding for different Bols

#### WaveformViewer
- Display waveform of selected Bol
- Show playback position
- Support zoom in/out
- Visual tempo indicators

#### ControlPanel
- JSlider for tempo (60-800 BPM)
- JSlider for variation/randomization
- JCheckBox for various options
- JButton for play/stop/record

## File Format Specifications

### Composition File Format (.naad)
```json
{
  "version": "2.0",
  "metadata": {
    "name": "Composition Name",
    "composer": "Composer Name",
    "created": "2024-08-19T16:55:41Z",
    "notes": "Description"
  },
  "settings": {
    "defaultTempo": 180,
    "timeSignature": "16/4"
  },
  "loops": [
    {
      "name": "Loop 1",
      "beats": 16,
      "tempo": 180,
      "bols": [
        {"name": "Dha", "position": 0, "variant": 1},
        {"name": "Tin", "position": 2, "variant": 0}
      ]
    }
  ],
  "sequence": [0, 0, 1, 0]
}
```

### Loop File Format (.loop)
```json
{
  "name": "Basic Teentaal",
  "beats": 16,
  "tempo": 180,
  "timeSignature": "16/4",
  "bols": [
    {"name": "Dha", "position": 0, "accent": true},
    {"name": "Dha", "position": 4},
    {"name": "Tin", "position": 8},
    {"name": "Ta", "position": 12}
  ],
  "properties": {
    "difficulty": "beginner",
    "taal": "teentaal"
  }
}
```

## Performance Requirements

### Memory Usage
- **Maximum RAM**: 512MB for typical usage
- **Bol Samples**: Load on demand, cache frequently used
- **Composition Size**: Support compositions up to 1000 loops
- **Concurrent Playback**: Handle 50+ simultaneous audio streams

### Response Time
- **UI Responsiveness**: All UI actions <100ms
- **Audio Latency**: <50ms from user input to sound
- **File Loading**: Large compositions <2 seconds
- **Startup Time**: Application launch <3 seconds

### Scalability
- **Sample Library**: Support 1000+ Bol samples
- **Composition Length**: Handle 30+ minute compositions
- **Loop Complexity**: 64+ bols per loop
- **Concurrent Users**: Single user application

## Error Handling Strategy

### Audio Errors
```java
public enum AudioError {
    FILE_NOT_FOUND,
    UNSUPPORTED_FORMAT,
    PLAYBACK_DEVICE_UNAVAILABLE,
    INSUFFICIENT_MEMORY,
    CORRUPTED_AUDIO_FILE
}

public class AudioException extends Exception {
    private AudioError errorType;
    private String userMessage;
    
    // Provide user-friendly error messages
    // Log technical details for debugging
}
```

### File I/O Errors
- Graceful handling of missing files
- Backup/recovery for corrupted compositions
- Version compatibility checks
- User-friendly error messages

### UI Error Handling
- Non-blocking error dialogs
- Status bar for minor warnings
- Progress indicators for long operations
- Undo/redo functionality

## Testing Strategy

### Unit Testing
- **Audio Engine**: Test each Bol playback, mixing functions
- **Core Logic**: Test composition/loop data structures
- **File I/O**: Test save/load with various file formats
- **Utilities**: Test helper functions

### Integration Testing
- **Audio + UI**: Test playback controls
- **File + Core**: Test file loading into compositions
- **Complete Workflows**: Test full user scenarios

### Performance Testing
- **Audio Latency**: Measure and optimize timing
- **Memory Usage**: Profile memory consumption
- **Concurrent Playback**: Test multiple simultaneous sounds
- **Large Compositions**: Test with complex compositions

### Cross-Platform Testing
- **Windows**: Test on Windows 10/11
- **macOS**: Test on recent macOS versions
- **Linux**: Test on Ubuntu/Fedora
- **Audio Devices**: Test with various audio hardware

## Deployment Strategy

### Build Configuration
```xml
<!-- Maven pom.xml example -->
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <javafx.version>17.0.2</javafx.version>
</properties>

<dependencies>
    <!-- JavaFX for UI -->
    <!-- JUnit for testing -->
    <!-- Apache Commons for utilities -->
</dependencies>

<plugins>
    <plugin>
        <groupId>org.openjfx</groupId>
        <artifactId>javafx-maven-plugin</artifactId>
    </plugin>
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
    </plugin>
</plugins>
```

### Distribution
- **JAR**: Executable JAR with dependencies
- **Native Installers**: Platform-specific installers
- **App Store**: Consider distribution through app stores
- **Web Start**: Optional Java Web Start deployment

## Security Considerations

### File Security
- Validate all file inputs
- Sanitize file paths
- Limit file size uploads
- Check file permissions

### Audio Security
- Validate audio file headers
- Limit memory allocation for audio
- Handle malformed audio files gracefully
- Prevent buffer overflow in audio processing

This technical specification provides the detailed blueprint that interns need to implement the Java version of Naad successfully.
