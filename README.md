# BabyJokes

> [!WARNING]
> **This project is deprecated and no longer maintained.** Its video and audio processing has been replaced by [VideoAnnotator](https://github.com/InfantLab/VideoAnnotator), with [Video Annotation Viewer](https://github.com/InfantLab/video-annotation-viewer) for reviewing the results. The code below is kept for reference only. The **data** section is current.

This repo held the original toolkit for analysing, processing and visualising the BabyJokes videos, including video, audio and annotation workflows.

## Data

The videos analysed here are now openly available. They are 2019–2020 webcam recordings from Lookit, in which parents played five laughter games with their babies.

| Set | Clips | Sessions | Access | Where |
|---|---|---|---|---|
| Public | 390 | 26 | Open, CC BY 4.0 | Zenodo: [10.5281/zenodo.23808042](https://doi.org/10.5281/zenodo.23808042) |
| Scientific (includes the public set) | 1,380 | 90 | Authorised Databrary researchers | Databrary: [10.17910/B7.2013](https://doi.org/10.17910/B7.2013) |

- **Which set:** each family chose how their video could be shared, and that choice decides which set its clips are in. Sessions without permission to share are not released.
- **File names:** both deposits use `ChildID.sessN.jokeJ.repR.takeT.JokeName.mp4`. Older code and notebooks in this repo use the earlier names, which had no session field (`ChildID.jokeJ.repR.takeT.JokeName`).
- **Games:** Peekaboo, Nom nom nom, That's not a hat!, Tearing paper and That's not a cat!. The Zenodo README describes each one.

### Citing the data

> Addyman, C. (2026). *BabyJokes: webcam videos of infants and parents playing laughter games at home (Lookit, public set)* (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23808042

> Addyman, C. (2026). *BabyJokes: infants and parents playing laughter games at home (Lookit 2019–2020)* [Data set]. Databrary. https://doi.org/10.17910/B7.2013

## Original toolkit (deprecated)

These instructions are for the old code. For new work, use [VideoAnnotator](https://github.com/InfantLab/VideoAnnotator).

### Quick Start

- For most users, the easiest way to get started is with our dev container or Conda environment.
- For detailed setup instructions, troubleshooting, and advanced configuration, see the [Installation.md](docs/Installation.md) page.

### Features
- Video and audio processing
- Data annotation and visualization
- Jupyter notebooks for analysis
- Support for both local and containerized workflows

### Documentation
- [Installation & Setup Guide](docs/Installation.md)
- [Troubleshooting](Troubleshooting.md)
- [Data Formats](data/Data Formats.md)

---

For more information, please refer to the detailed [Installation.md](docs/Installation.md) guide.
