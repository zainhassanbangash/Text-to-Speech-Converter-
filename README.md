# Python Text-to-Speech

A small Windows text-to-speech program that reads text aloud using the built-in Windows Speech Synthesizer.

## Requirements

- Windows
- Python 3
- Windows PowerShell and the built-in `System.Speech` assembly

No third-party Python packages are required.

## Run

Open PowerShell or Command Prompt in the folder containing `py_text_to_speech.py`, then run:

```powershell
python py_text_to_speech.py
```

When prompted, type the text you want spoken. The synthesizer reads it aloud through your computer's default audio output. This version does not save an audio file.

## Note

This is a beginner project and currently passes the entered text into a PowerShell command. Avoid using it with untrusted input; quotes and special characters may also cause problems. Review or improve the command handling before sharing it for general use.
