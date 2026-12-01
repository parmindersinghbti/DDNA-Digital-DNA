# Digital DNA (DDA)

**A local-first research prototype for continuous behavioral authentication.**

Digital DNA explores whether interaction patterns—such as typing rhythm and mouse movement—can help verify that the enrolled user remains at a desktop session. It includes a PyQt6 desktop application, profile enrollment and training, anomaly-detection models, score fusion, and an experimental continuous-learning pipeline.

> **Important:** This is a research and learning project, not a validated security product. Behavioral signals can be noisy and can incorrectly accept or reject a user. Do not rely on it as the sole means of authentication or as a replacement for operating-system security controls.

## What it includes

- **Desktop capture:** keystroke timing, mouse movement, and application context collectors.
- **Feature extraction:** windowed typing and pointer behavior features, with additional motion and touch feature modules.
- **Per-modality anomaly detection:** One-Class SVM for keystroke profiles and Isolation Forest for mouse profiles, with an optional ensemble that combines primary models with Mahalanobis and autoencoder scorers.
- **Continuous trust decisions:** combines available modality scores, smooths them over time, and reports `ALLOW`, `WARN`, or `LOCK` states.
- **Desktop UI:** profile enrollment, model training, live monitoring, settings, and a system tray interface.
- **Experimental adaptation:** a background learner and drift detection components for updating profiles over time.
- **Mobile ingestion prototype:** motion and touch collectors with a small HTTP API that binds to `127.0.0.1:8088` by default.

The mobile modules are an ingestion framework, not a complete mobile app. Model results and thresholds are experimental and have not been independently validated.

## Requirements

- Python 3.11 or later
- A desktop environment supported by PyQt6 and `pynput`
- OS permission to capture keyboard and mouse events (where required)

## Quick start

### Windows (PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run_app.py
```

### macOS or Linux

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run_app.py
```

On macOS, grant the app or terminal the Accessibility/Input Monitoring permissions required by your system. Linux desktop environments may require additional input-device permissions. If capture is unavailable, check your OS security settings and `pynput` support for your session.

The headless runner is also available:

```bash
python app/daemon.py --help
python app/daemon.py --user demo
```

Automatic workstation locking is opt-in. Avoid enabling it until you have tested enrollment and decisions in a non-critical session.

## Typical workflow

1. Start the desktop app and create/select a profile.
2. Record enrollment activity so the app can collect examples of the user's normal behavior.
3. Train and save the profile's models.
4. Start monitoring and review the live modality scores, trust score, and decisions.
5. Treat warnings and locks as signals to investigate—not as proof of identity.

Profiles and model files are stored locally under `data/` and `models/saved/`. This repository does not include enrolled user profiles or trained local models.

## Privacy and security

This software captures highly sensitive behavioral data. Use it only with informed consent, on devices you control, and in compliance with applicable laws and organizational policies.

- Keystroke events include timing and salted, hashed key identifiers; the collector does not build a text buffer. Hashing does **not** make behavioral data anonymous or impossible to correlate.
- Mouse coordinates, movement timing, and application context may also be sensitive.
- Data collection, processing, profiles, and models are designed to remain local; review your deployment and integrations before relying on that assumption.
- Local profiles and model artifacts are excluded from Git by `.gitignore`. Check `git status` before publishing or sharing a copy of the project.
- The mobile HTTP API has no authentication and permissive CORS headers. Its default loopback binding is intended for local development; **do not expose it to an untrusted network**.
- Automatic workstation locking is disabled by default in the desktop app and daemon.

See [docs/privacy.md](docs/privacy.md), [docs/data-schema.md](docs/data-schema.md), and [docs/architecture.md](docs/architecture.md) for additional details.

## Run tests

```bash
python -m pytest
```

Some collector behavior depends on OS-level input permissions and may not be testable in every environment.

## Repository layout

```text
app/          Desktop GUI and headless daemon
collectors/   Desktop input and mobile sensor collectors
core/         Enrollment, profiles, authentication, and adaptation
features/     Behavioral feature extraction
fusion/       Score fusion, trust scoring, and decisions
models/       Modality models and ensemble scoring
docs/         Architecture, privacy, and data-schema notes
notebooks/    Exploratory analysis and model experiments
scripts/      Training, evaluation, and development utilities
tests/        Automated tests
```

## License

Released under the MIT License. See [LICENSE](LICENSE).
