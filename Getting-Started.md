# Getting Started

STAMPS has two parts:

1. **Recording**: the platform in [`platform/`](https://github.com/arnaudat/stamps/tree/main/platform), a C# application built on [Microsoft \psi](https://github.com/microsoft/psi), records synchronized motion (Pozyx), physiology (L.I.F.E. garments), audio, and video (wired cameras).
2. **Post-processing**: the Python package in [`processing/`](https://github.com/arnaudat/stamps/tree/main/processing) extracts features from the recordings (transcription, speaker diarization, speech, physiological, and position features).

## Requirements

| Part | Requirements |
|---|---|
| Recording | Windows, .NET Framework 4.8, Visual Studio 2022 (x64) |
| Pozyx streaming | Raspberry Pi with Python 3 and an MQTT broker (for example Mosquitto), connected by USB to one Pozyx anchor |
| Post-processing | Python 3.10, FFmpeg, an NVIDIA GPU for transcription |

Each sensor can be turned off in [`Parameters.cs`](https://github.com/arnaudat/stamps/blob/main/platform/Parameters.cs), so you only need the hardware you record.

## Setting up the platform

1. Open `platform/Monitoring.csproj` in Visual Studio. The NuGet packages are restored automatically.
2. In `Parameters.cs`:
   - choose the sensors to record: `Audio_on`, `Pozyx_on`, `Physio_on`, `Cameras_on`, `SpeechToText_on`;
   - set the folder where recordings are saved (`PSIPath`);
   - replace the example devices with your own: wired cameras (`CamerasDict`), microphone receivers and channels (`MicrophonesDict`), L.I.F.E. garment IDs (`LoggersDict`), and Pozyx tag IDs (`TagsDict`).
3. Describe the room in `Pozyx/Config/anchors.csv` (anchor IDs and positions in mm) and, optionally, `Pozyx/Config/objects.csv`.
4. Set the credentials as environment variables (see [`.env.example`](https://github.com/arnaudat/stamps/blob/main/.env.example)):

| Variable | Used for |
|---|---|
| `STAMPS_POZYX_MQTT_USERNAME`, `STAMPS_POZYX_MQTT_PASSWORD` | MQTT broker of the Pozyx stream (same values on the Raspberry Pi) |
| `STAMPS_AZURE_SPEECH_KEY`, `STAMPS_AZURE_SPEECH_REGION` | Azure speech-to-text, only when `SpeechToText_on` is enabled |

## Setting up the Pozyx streaming

The Pozyx data are streamed by a Raspberry Pi running [`platform/RaspberryPi/pozyx_streaming.py`](https://github.com/arnaudat/stamps/tree/main/platform/RaspberryPi). On the Pi:

```bash
pip install -r requirements.txt
export STAMPS_POZYX_MQTT_USERNAME=<user>
export STAMPS_POZYX_MQTT_PASSWORD=<password>
python3 pozyx_streaming.py --broker localhost --connected-anchor <ID of the anchor plugged into the Pi>
```

On the platform, set `PozyxRemoteIP` in `Parameters.cs` to the host name or IP address of the Pi. When a recording starts, the platform sends the anchors, the tags, and the session name to the Pi, which then streams the position and IMU data of every tag. The Pi also keeps a backup of everything it sends; see its [README](https://github.com/arnaudat/stamps/blob/main/platform/RaspberryPi/README.md) to resume a session after a restart.

## Recording a session

1. In [`Program.cs`](https://github.com/arnaudat/stamps/blob/main/platform/Program.cs), describe the session, add the cameras, and add the participants with the sensors they wear (use `Logger.None`, `Tag.None`, or `Microphone.None` for a sensor a participant does not wear).
2. Start the Pozyx streaming on the Raspberry Pi, if used.
3. Build and run the platform (x64). The recording starts immediately.
4. Type `s` and Enter to save the session, then press Enter to stop \psi.

The streams are saved as \psi stores in `PSIPath` and can be opened with [PsiStudio](https://github.com/microsoft/psi/wiki/Psi-Studio).

## Exporting the audio

The audio of each participant is stored as \psi audio buffers. To export one WAV file per participant, with silence wherever nothing was recorded:

```
ORMonitoring.exe export <recordings folder> <output folder>
```

Each participant N is written to `<output folder>\N\Audio\Psi\full_recording.wav`, with its start time (UTC) in `full_recording_time.txt`. This is the layout expected by the post-processing code. See the [platform README](https://github.com/arnaudat/stamps/blob/main/platform/README.md#exporting-the-audio) for details.

## Post-processing

Tested environment: Python 3.10.10 on Windows 11 with an NVIDIA GPU (PyTorch 2.2.2 built for CUDA 12.1).

### 1. Python packages

From the repository root:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r processing/requirements.txt
pip install --no-deps "whisperx @ git+https://github.com/m-bain/whisperx.git@5012650d0f3d8966f3ea517762f952a624996d32"
```

[`requirements.txt`](https://github.com/arnaudat/stamps/blob/main/processing/requirements.txt) pins the libraries at the versions used for the Surg-STAMPS paper. WhisperX is installed separately with `--no-deps` because the commit used declares newer torch and numpy versions than the ones the paper's results were produced with; its runtime dependencies are pinned in `requirements.txt`.

### 2. FFmpeg

FFmpeg is not installed by pip. Use the same Windows build as the paper:

| Program | Build used | Download | Used for |
|---|---|---|---|
| FFmpeg | `ffmpeg-7.0.2-full_build` ([gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) | [ffmpeg-7.0.2-full_build.zip](https://github.com/GyanD/codexffmpeg/releases/download/7.0.2/ffmpeg-7.0.2-full_build.zip) | Loading audio files in WhisperX |

Unzip it and add its `bin` folder to `PATH`, for example `C:\Libraries\ffmpeg-7.0.2-full_build\bin`. Open a new terminal and check with `ffmpeg -version`.

### 3. Credentials

Speaker diarization uses pyannote models from Hugging Face. Create a Hugging Face access token, accept the pyannote model terms, and set it as the `HF_TOKEN` environment variable.

### 4. Running

Run code from the repository root, so that modules import as `processing.<folder>.<module>` (for example `import processing.core.dataset`). The Whisper and pyannote models download automatically on first use. The audio files expected for each participant are described in the [processing README](https://github.com/arnaudat/stamps/blob/main/processing/README.md#audio-input).
