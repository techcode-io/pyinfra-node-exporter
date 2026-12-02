---
name: 🐛 Bug Report
about: Report something that is not working as expected
title: '[Bug]: '
labels: 'type=defect,status=research'
assignees: ''
---

## :bug: Bug Description
A clear and concise description of what the bug is.

## ✅ Expected Behavior
What you expected to happen.

## ❌ Actual Behavior
What actually happened.

## 🔁 Steps to Reproduce
Steps to reproduce the behavior, ideally as a minimal deploy script:
```python
from pyinfra_node_exporter import install

install(...)
```

## 🖥️ Environment
- Controller OS: [e.g. macOS 26.x, Ubuntu 24.04]
- Target OS: [e.g. Debian 13, Ubuntu 24.04]
- Python: [e.g. 3.12.8]
- pyinfra version: [e.g. 3.10.0]
- pyinfra-node-exporter version / commit: [e.g. 0.1.0 or commit hash]

## 📸 Screenshots / Logs
If applicable, add screenshots, logs, or pyinfra output (`-v` / `--debug`).

## 🧠 Additional Context
Any other context about the problem (workarounds, frequency, etc.).
