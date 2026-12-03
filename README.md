<h1 align="center">VieNeu-TTS on Google Colab</h1>

<p align="center">
  <a href="https://colab.research.google.com/github/ngojclee/VieNeu-Collab-Google/blob/main/VieNeu_TTS.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-10a37f?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/runtime-Google_Colab_GPU-f9ab00?style=flat-square" alt="Google Colab GPU" />
</p>

<p align="center">
  One-click Google Colab notebook that installs <code>uv</code>, clones <a href="https://github.com/pnnbao97/VieNeu-TTS">VieNeu-TTS</a>, syncs GPU dependencies, and launches the VieNeu-TTS Web UI.
</p>

---

## Quick Start

1. Click the **Open in Colab** badge above to open [`VieNeu_TTS.ipynb`](./VieNeu_TTS.ipynb).
2. In Colab, switch runtime to a GPU: **Runtime → Change runtime type → T4 GPU** (or better).
3. Run the cells in order:
   - **Cell 1**: Installs `uv`.
   - **Cell 2**: Clones `pnnbao97/VieNeu-TTS` and installs GPU packages (`uv sync --group gpu`).
   - **Cell 3**: Starts the Web UI (`uv run vieneu-web`) and prints the public Gradio link.

## Credits

- Upstream TTS project: [pnnbao97/VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS)

## License

This notebook wrapper is licensed under the [MIT License](./LICENSE). Upstream VieNeu-TTS remains under its own repository license.
