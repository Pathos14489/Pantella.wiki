# Speech To Text Modules
In Pantella, the Speech To Text (STT) module is responsible for converting the player's speech to text. The STT module is loaded at startup by it's module loader. It is imported at startup, but only one is in use at any point. You can set which ones are being loaded in the interface config for the game you're playing, or you can override it in your config.json file. The config.json file is located in the Pantella repository directory. Typically the STT used is faster-whisper.

## Base STT Class

The base STT class is responsible for initializing the speech recognizer, adjusting the microphone for ambient noise, setting the audio threshold, setting the listen timeout, setting the pause threshold, and converting the player's speech to text. The base STT class has the following methods:

- `__init__(self, game_interface)`: Initializes the speech recognizer.
- `initialize(self)`: Initializes the speech recognizer.
- `unload(self)`: Unloads the speech recognizer.
- `recognize_input(self, possible_names_list)`: Recognizes input from the microphone and returns the transcript.

## Method Details

### `__init__(self, game_interface)` Method
Initializes the speech recognizer. The `game_interface` parameter is the game interface that the speech recognizer is associated with. When creating a new speech recognizer, you should call the parent class's `__init__` method to ensure that the speech recognizer is initialized.

### `initialize(self)` Method
Initializes the speech recognizer. This method initializes the speech recognizer and adjusts the microphone for ambient noise. If the audio threshold is set to 'auto', the microphone is adjusted for ambient noise. If the audio threshold is set to a specific value, the energy threshold is set to that value.

### `unload(self)` Method
Unloads the speech recognizer. This method unloads the speech recognizer and deletes the recognizer and microphone objects.

### `recognize_input(self, possible_names_list)` Method
Recognizes input from the microphone and returns the transcript. This method recognizes input from the microphone and returns the transcript when called. This method should be overwritten by the child class.

## Example Usage
```python
from src.stt_types.base_stt import base_Transcriber

stt_slug = "example_stt"

class Transcriber(base_Transcriber):
    def __init__(self, game_interface):
        global stt_slug
        super().__init__(game_interface)
        self.stt_slug = stt_slug

    def recognize_input(self, possible_names_list):
        """Recognize input from mic and return transcript"""
        logging.info('Recognizing input...')
        prompt = ",".join(possible_names_list)
        transcript: str = get_transcript_from_mic(prompt)
        return transcript
```