# Voice Cloner voices

Voices that people recorded themselves and shared for Voice Cloner. In Voice Cloner, look under **Community voices**, type `thatluigiguyy/voice-cloner-voices` and press **Show**.

## Rules

- **Only share your own voice.** No friends, family, celebrities or characters.
- **Think first:** everybody can download a shared voice and make it say anything. A copy that somebody already downloaded can't be taken back.
- If you are under 18, ask a parent or guardian first.
- Don't use these voices to trick people or to pretend to be somebody.
- To have a voice removed, open an issue.

## How a voice is added

Every voice is one file, `voices/<id>.npz`, and one entry in `index.json`:

```json
{ "id": "my-voice", "name": "My voice", "by": "me", "sha256": "the SHA-256 of the file" }
```

The `id` uses small letters, numbers and dashes. Add both in a pull request and say that it's your own voice. Voice files hold only numbers and the text that was read.