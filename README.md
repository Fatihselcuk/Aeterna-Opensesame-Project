# Aeterna OpenSesame Project: 100 experiments for OpenSesame

A library of 100 experiments in cognitive and experimental psychology for OpenSesame 4. Most experiments are available in English and Turkish.

## What is in it

- `Core 50 Experiment/` and `Other Experiments/`: one folder per experiment
- `Core 50 Documents/`: documentation of the Core 50 in English and Turkish. The other 50 experiments have theirs in their own folder.
- `Checklists/Checklist.xlsx`: what was checked, how each experiment differs from its source article, and the latest changes

An experiment folder can contain:

- `Code-free (Builder)/`: version without Python scripts
- `With inline scripts/`: version with Python scripts
- `Screenshots Desktop Version/`
- `References.txt`
- `MindProbe Version & Screenshots & Data/`: browser version (`.jzip`) for some experiments. **The data in these folders are test data, not data of participants.**

`EN` and `TR` in a file name stand for English and Turkish. Names of items and variables are English in both. A few experiments exist in only one language because their words come from norms in that language.

## How to use it

Open an `.osexp` file in OpenSesame. The item `READ_ME` in the experiment explains what you can change.

## Please note

- The Turkish versions are translations and will be tried out in a pilot study.
- The experiments were tested with simulated participants on macOS. Check timing on your own computer before you collect data.

## Credits

Project, choice of experiments, design decisions and checks: Fatih Selçuk.
The experiment files, translations and documentation were made with the help of Claude (Anthropic), an AI assistant.

## Licence

Copyright (c) 2026 Fatih Selçuk. Licensed under [CC BY 4.0](LICENSE): you may share and adapt the experiments if you give credit. Some words and programs come from other sources and keep their own licence, see [THIRD_PARTY.md](THIRD_PARTY.md). Please also cite the articles in `References.txt`.
