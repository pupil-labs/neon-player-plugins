# Neon Player Plugins 

A curated list of plugins for [Neon Player](https://docs.pupil-labs.com/neon/neon-player/) by [Pupil Labs](https://pupil-labs.com/) and the community.

Neon Player allows you to extend its functionality through Python plugins. This repository serves as a central hub to discover, share, and collaborate on these plugins.

> [!TIP]
> Check out how to [install them](https://docs.pupil-labs.com/neon/neon-player/plugin-api/) or [create them](https://docs.pupil-labs.com/neon/neon-player/develop-your-own-plugin/).


- [Neon Player Repo & API](https://github.com/pupil-labs/neon-player-beta?tab=readme-ov-file) | [Plugin API](https://pupil-labs.github.io/neon-player/dev/api/plugin/) | [Demo Plugin](https://github.com/pupil-labs/neon-player/blob/main/examples/plugins/demo_widgets.py)

> [!WARNING]
> Plugins in this repository may be subject to individual licenses set by their authors in the source code, documentation, or README.md table. All plugins are provided "as-is." Pupil Labs assumes no responsibility for their functionality or support.

## Contents

- [Video & External Cameras](#video--external-cameras)
  - [external_camera.py](#external_camerapy)
  - [external_camera_manual_sync.py](#external_camera_manual_syncpy)
  - [depth_estimation.py](#depth_estimationpy)
  - [visual_context.py](#visual_contextpy)
- [Audio Processing](#audio-processing)
  - [transcribe.py](#transcribepy)
- [Data Integrations & Biometrics](#data-integrations--biometrics)
  - [gps.py](#gpspy)
- [Cloud & Synchronization](#cloud--synchronization)
  - [cloud_events.py](#cloud_eventspy)
- [Gaze Mapping & AOIs](#gaze-mapping--aois)
  - [NRIM 2D](#nrim-2d)

---
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [License](#license)

## Video & External Cameras

### [external_camera.py](https://github.com/pupil-labs/npp-external-camera)

| Screenshot |                                                                            Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |--------------------------------------------------------------------------------------------------------:|--------------------------------------: |--------:	|--------------------:	|--- |
| ![external camera plugin screenshot](./assets/external_camera.webp)	| External camera plugin. Loads an external camera video and presents it in sync with Neon's scene video. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (24/07/26) | - | MIT |

**Detailed Description:**

Requires a `.mov` format video with `.time` file that includes timestamps for each frame. Shows the external view in a Picture-in-Picture (PiP) window that can be resized, rotated, moved around, or changed in transparency. Also adds frame scrubbing capabilities, accessible with shortcuts (`Shift + H` / `Shift + L`) and the posibility to dock it to the main window to see it side-by-side with the scene camera.

**Notes:**
A tutorial on generating `.time` files while recording will be published soon. In the meantime, use the [external_camera_manual_sync.py](https://github.com/pupil-labs/npp-external-camera-manual-sync) plugin to manually sync your external camera video and generate the file.

### [external_camera_manual_sync.py](https://github.com/pupil-labs/npp-external-camera-manual-sync)

| Screenshot | Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |-------:	|--------------------------------------: |--------:	|--------------------:    |--- |
| ![external camera manual sync plugin screenshot](./assets/external_camera_manual_sync.webp)    | External camera manual sync plugin. Loads an external camera video (.mp4) and presents a slider to manually sync frames. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (24/07/26) | - | MIT |

**Detailed Description:**

Designed for external cameras like GoPros that have been recorded with out syncing. Use the slider to match the external frame with the scene camera. Once matched, press "Generate .time" to create a compatible synced format that can be seamlessly used with the `external_camera.py` plugin.

### [depth_estimation.py](https://github.com/pupil-labs/npp-depth-estimation)

| Screenshot | Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |-------:	|--------------------------------------: |--------:	|--------------------:    |--- |
| ![depth estimation plugin screenshot](./assets/depth_estimation.webp)    | Depth Estimation plugin. Loads a Neon recording and estimates depth using Depth Anything V3 models, specifically the optimized implementation provided by the [Awesome Depth Anything 3](https://github.com/Aedelon/awesome-depth-anything-3) repository. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (11/08/26) | - | MIT |

**Detailed Description:**

Load a Neon recording, enable the plugin, and select your preferred model. The plugin generates a depth map for every scene frame and extracts the depth value at the wearer's exact gaze coordinates (X, Y). Multiple model sizes are available, allowing you to prioritize faster processing speeds or metric depth output based on your project needs. For further details see the [Alpha Lab article](https://docs.pupil-labs.com/alpha-lab/depth-estimation/).

### [visual_context.py](https://github.com/pupil-labs/npp-visual-context)

| Screenshot | Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |-------:	|--------------------------------------: |--------:	|--------------------:    |--- |
| ![visual context plugin screenshot](./assets/visual_context.webp) | Visual Context plugin. Generates local, timestamped scene-video captions using vision-language models (Liquid AI LFM3-VL / Qwen3-VL) with gaze projection, keyword-to-event creation, and an embedded MCP server. | [@pupil-labs](https://github.com/pupil-labs) | 6.1.1 (25/11/26) | - | MIT |

**Detailed Description:**

Runs a local vision-language model (via MLX on Apple Silicon or HuggingFace `transformers` on CUDA GPUs) directly on Neon scene video—no cloud, API key, or upload required. Captions are overlaid during playback, searchable, exportable as CSV, convertible into Neon Player events from keywords, and queryable via an embedded MCP server. See the [Scene Captioning Alpha Lab guide](https://docs.pupil-labs.com/alpha-lab/scene-captioning/) for details.

## Audio Processing

### [transcribe.py](https://github.com/pupil-labs/npp-transcribe)

| Screenshot | Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |-------:	|--------------------------------------: |--------:	|--------------------:	|--- |
| ![transcribe plugin screenshot](./assets/transcribe.webp) | Audio Transcription & Subtitles plugin. Leverages Whisper and pyannote.audio for speech recognition and speaker diarization. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (24/07/26) | - | MIT |

**Detailed Description:**

Similar to [Audio Event Annotations](https://docs.pupil-labs.com/alpha-lab/audio-event-annotations/) article on our Alpha Lab, this plugin creates events on word boundaries, but operates entirely locally within Neon Player. Powered by Whisper for speech recognition and pyannote.audio for speaker diarization, it transcribes audio, identifies different speakers, and generates subtitle files for video playback or further analysis.

## Data Integrations & Biometrics

### [gps.py](https://github.com/pupil-labs/gps-alpha-lab/tree/main/npp-gps)

| Screenshot |                                                                                        Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |--------------------------------------------------------------------------------------------------------------------:|--------------------------------------: |--------:	|--------------------:	|--- |
| ![gps plugin screenshot](./assets/gps.webp)	|        GPS tracking and visualization plugin. Loads GPS data from Garmin/Polar devices or the Neon Companion Phone. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (24/07/26) | - | MIT |

**Detailed Description:**

Drop the file into your recording folder. If you used our Alpha Lab's [gps tool](https://docs.pupil-labs.com/alpha-lab/gps), no offset is needed. For third-party devices such as Garmin or Polar, a time offset control is available to align data. The plugin provides an interactive map visualization showing the traveled path, events as landmarks, and a customizable minimap. It also includes GPS kinematics graphs (speed and acceleration), along with Heart Rate (HR) and Elevation graphs when loading Garmin data.
## Cloud & Synchronization

### [cloud_events.py](https://github.com/pupil-labs/npp-cloud-events)

| Screenshot |                                                                  Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |----------------------------------------------------------------------------------------------:|--------------------------------------: |--------:	|--------------------:	|--- |
| ![cloud-events plugin screenshot](./assets/cloud_events.webp)	| Pupil Cloud events plugin. Pull, push and compare events between Neon Player and Pupil Cloud. | [@pupil-labs](https://github.com/pupil-labs) | 6.0.13 (24/07/26) | - | MIT |

**Detailed Description:**

Synchronize and manage events between Neon Player and Pupil Cloud. This plugin allows you to push, pull, and compare event data directly within Neon Player to keep your recordings aligned across both platforms.

## Gaze Mapping & AOIs

### [NRIM 2D](https://github.com/a-solonskyi/nrim)

| Screenshot | Brief description / Comments | Author | Date/Version last tested | Link (if external) | License |
|--- |--- |--- |--- |--- |--- |
| ![NRIM 2D plugin screenshot](./assets/nrim.webp) | NRIM 2D (*NRIM is Not a Reference Image Mapper*) maps gaze and fixations from the scene video onto a reference image (poster, package, ad, screen), with AOIs, heatmaps, scanpaths and fixation review. Works best with flat-like stimuli. | [@a-solonskyi](https://github.com/a-solonskyi) | 6.1.1 (29/11/26) | [Repo Link](https://github.com/a-solonskyi/nrim) | MIT |

**Detailed Description:**

Finds the reference image in every scene frame (SIFT features + homography on lens-undistorted coordinates) and maps gaze and fixations onto it, entirely locally with no cloud upload. Frames that fail a quality check are rejected rather than guessed, and every gaze sample gets an explicit status. Inside Neon Player you can pick the analysis window (whole recording or between two events), draw AOIs (rectangles/polygons), review doubtful fixations and correct them by hand (logged and reversible), and export R-ready CSVs, AOI metrics, heatmaps, scanpath plots and an interactive offline `report.html`. A command-line tool (`nrim batch`) processes whole studies.

Each frame is matched to the reference as one surface, so it works best with flat-like stimuli (posters, packages, displays, shallow objects). Deep 3D scenes such as shelves or whole rooms work poorly. It is not a replacement for Pupil Cloud's 3D Reference Image Mapper.

**Notes:** Pilot release (v0.9.1). Tested on macOS with Neon Player 6.1.1, using native recordings and Pupil Cloud downloads. Windows is untested so far.

## Contributing

Contributions are very welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

The repository structure and documentation are licensed under the [MIT License](LICENSE.md). Individual plugins may be subject to separate licenses as noted in their respective source code or table entries.
