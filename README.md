# A Quantitative Graph-Based Analysis of Electronic Tracks

Quantitative analysis of electronic music using graph-based methods. This project builds directed weighted networks from audio and MIDI representations of music, then extracts topological and information-theoretic features (reciprocity, entropy, efficiency, modularity) to characterize musical structure and complexity.

Based on the methodology from Di Marco et al. for note-transition networks, extended with timbral state graphs from audio features.

## Project Structure

```
├── Phd/                        # Main working directory
│   ├── utils/                  # Python utility modules
│   │   ├── AudioCleaning.py    # Band-pass filtering, silence trimming, loudness normalization
│   │   ├── FeatureExtraction.py# Frame-wise audio features + timbral state graph
│   │   ├── utils_Sota.py       # Graph analysis (NetworkX-based) for MIDI & audio
│   │   ├── utils_Sota_Midi.py  # Graph analysis (dict-based) for MIDI data
│   │   └── wav_to_midi.py      # WAV-to-MIDI conversion via basic_pitch
│   ├── Clean_Wav_Audio/        # Preprocessed WAV files
│   ├── Midi_Audio/             # MIDI files
│   ├── Raw_Wav_Audio/          # Original WAV files
│   ├── claude.ipynb            # Advanced audio/MIDI analysis notebook
│   ├── compare.ipynb           # Comparison: Di Marco et al. vs custom pipeline
│   ├── melo.ipynb              # Onset-based melodic analysis
│   └── test.ipynb              # Recurrence network experiments
├── main.ipynb                  # Main analysis notebook (audio cleaning + clustering)
├── Conference imgs/            # Conference presentation images
├── Papers/                     # Reference papers (PDFs)
├── messy/                      # Experimental data and early prototypes
└── requirements.txt            # Python dependencies
```

## Installation

```bash
pip install -r requirements.txt
```

## Utils Modules

- **AudioCleaning**: Band-pass filter, silence trimming, loudness normalization for raw audio
- **FeatureExtraction**: Extracts spectral, MFCC, chroma, energy, and onset features; builds timbral state graphs via K-Means clustering
- **utils_Sota**: NetworkX-based graph construction and metrics (reciprocity, entropy, efficiency, interval embedding) for both MIDI and audio chroma sequences
- **utils_Sota_Midi**: Dict-based graph construction and comprehensive metrics for MIDI note-transition networks, including null models and UMAP projection
- **wav_to_midi**: CLI tool to convert WAV files to MIDI using Spotify's basic-pitch
