# MockDeu - Advanced Visa Interview Simulator
[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/PROX-GOD/mockdeu)

MockDeu is a state-of-the-art, open-source AI simulator designed to prepare applicants for F-1 (Student) and B1/B2 (Business/Tourism) visa interviews. It leverages advanced Large Language Models (LLMs), real-time Speech-to-Text (STT), and Text-to-Speech (TTS) to create a realistic and immersive interview experience.

## Features

-   **Dual Interface**: Choose between a robust **CLI** or a premium **GUI** with an "Embassy" theme.
-   **Realistic AI Officer**: Simulates various officer personas (Strict, Skeptical, Friendly) and embassy contexts.
-   **Dual Visa Support**: Specialized training for F-1 and B1/B2 visa categories.
-   **Real-time Interaction**: Low-latency voice interaction using AssemblyAI and optimized TTS.
-   **Detailed Feedback**: Comprehensive post-interview analysis with critiques and improvement suggestions.
-   **Secure & Modular**: Built with security best practices and a modular architecture.

## Installation

1.  Clone the repository into a folder named `mockdeu` (the folder name must match the package name):
    ```bash
    git clone https://github.com/preshack/mockdeu.git
    cd mockdeu
    ```

2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3.  Configure API Keys:
    - Copy `.env.example` to `.env` (inside the `mockdeu/` folder).
    - Add your `OPENROUTER_KEY` and `ASSEMBLYAI_API_KEY`.

## Usage

The repository root **is** the `mockdeu` Python package (all modules use `mockdeu.*` imports), so it must be run from the directory that *contains* the `mockdeu/` folder, not from inside it:

```bash
cd ..            # parent directory of the mockdeu/ folder
python -m mockdeu.main
```

Follow the on-screen prompts to select your interface (CLI/GUI), visa type, officer style, and embassy context. Interview transcripts and feedback reports are written to a `cases/` folder in your current working directory at runtime.

## Project Structure

```text
mockdeu/                  # repository root = Python package
├── __init__.py
├── main.py               # entry point (python -m mockdeu.main)
├── config.py             # configuration and environment variables
├── utils.py
├── core/                 # core services (STT, TTS, LLM)
├── logic/                # business logic (interview flow, scoring, DS-160, feedback)
├── interfaces/           # UI implementations (CLI, GUI)
├── data/                 # static seed data
├── requirements.txt
├── .env.example
├── LICENSE
└── README.md
```

`cases/` (interview transcripts and feedback reports) is created at runtime in the working directory.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
