# Poha (beta)

Poha takes notes for your meetings on Windows: it records the call, writes the transcript, a summary and the action items, and keeps your calendar and tasks in one calm place. Your recordings and notes stay on your own computer, never on a Poha server. The transcript and notes are written by Groq with your own free API key, or, if you prefer, by AI models on your computer with nothing leaving it.

## Download

The beta needs a **passkey**: each one starts Poha on one computer for 90 days from its first use. Ask Danish for yours.

Go to **[Releases](https://github.com/danish-hasan1/poha-releases/releases/latest)** and download `Poha-windows-x64-setup.exe`.

**Beta note:** the beta installer is not signed yet, so Windows may show *"Windows protected your PC"*. Click **More info**, then **Run anyway**. Signed installers come with the full launch.

Requirements: Windows 10 or 11 (64-bit), at least 8 GB of memory, and a few GB of free disk space for the speech and notes models Poha downloads on first run.

## Privacy

*Draft for the beta. It will be reviewed before the paid launch.*

Poha is built so that your meetings are kept on your computer, and go only where you choose.

- **Recordings, transcripts, notes, summaries and tasks are stored only on your PC**, in your Windows user folder (`%APPDATA%\Poha`). Poha has no server that stores them.
- **Groq writes the transcript and notes, with your own key.** Each meeting's audio, its transcript, and questions you ask about your meetings go to Groq (groq.com) under your own free API key. Groq doesn't train AI on them and doesn't keep them, apart from logs it may hold for up to 30 days to check for abuse ([Groq: your data](https://console.groq.com/docs/your-data)). Your key is stored encrypted with Windows' own protection.
- **Or keep everything on your computer.** Choose "Use this computer's AI" and speech-to-text and notes run locally (about 6 GB of models). Then no meeting audio or text is sent anywhere.
- **No analytics or tracking.** Poha does not collect usage statistics, crash reports or telemetry.

Poha connects to the internet only for these things:

| What | Where it goes | What is sent |
| --- | --- | --- |
| Checking your beta passkey | Poha's beta server (Supabase) | Your passkey, a random ID for this computer (a one-way hash), its name, the Poha version. No meeting data. |
| Counting your meetings | Poha's beta server (Supabase) | When a meeting's notes are ready: its length in minutes and your passkey. Never its title, words or people. |
| Checking for updates | GitHub (this repository) | A normal download request. No meeting data. |
| Writing your transcripts and notes, if you add a Groq key | Groq (api.groq.com), with your own key | Each meeting's audio, its transcript, and questions you ask about your meetings. |
| Downloading the AI models, only if you choose this computer's AI | Hugging Face | A normal download request. No meeting data. |
| Your calendar, if you add a calendar link (ICS) | The calendar provider you chose | A request for your calendar file. No meeting data. |
| Importing from Granola, only if you choose to | Granola | Your Granola sign-in, to read your own notes. |

Copying or downloading a meeting's notes only happens when you click it, and goes where you choose.

**Recording consent:** recording laws differ by country and state, and some require everyone on a call to agree. Tell the people in your meeting that you are taking notes, and follow the rules that apply to you.

**Deleting your data:** delete a meeting in Poha to remove its notes, transcript and recording. To remove everything, uninstall Poha and delete the `%APPDATA%\Poha` folder.

## Tester terms

*Draft for the beta.*

- Poha is beta software, provided free for testing, as is, without warranty. It may have bugs; keep anything important backed up.
- Please send problems and ideas with **Send feedback** in the app (bottom-left menu).
- Don't share the installer outside the testing group without asking first.
- You are responsible for following the recording-consent rules that apply to your meetings.

## Open source and credits

Speech-to-text uses Parakeet TDT 0.6B v3 (NVIDIA, CC BY 4.0) and Whisper through whisper.cpp. Speakers are told apart with TitaNet Large (NVIDIA, CC BY 4.0) through sherpa-onnx and ONNX Runtime. Notes and answers use open-weight models (Gemma 4, gpt-oss or Qwen3 families) through llama.cpp.


Poha is based on [Yogurt](https://github.com/FrigadeHQ/yogurt) by Frigade, used under the MIT License. Poha is an independent project and is not affiliated with or endorsed by Frigade. Third-party licenses ship inside the app (`resources/licenses`).

Contact: Danish
