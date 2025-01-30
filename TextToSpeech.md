# Available Text To Speech Engines
Pantella supports multiple text to speech engines. These engines are used to convert text to speech for the player's character. The available text to speech engines are:

- <b>PiperTTS</b>(<b style="color:green">Also Available for Mantella</b>) is a fast and really easy to run on most computers. It doesn't require special hardware like a CUDA enabled GPU, runs on CPU, and I've ever managed to run it on my phone via Winlator. It's not the highest quality TTS in my opinion, but it's enabled by default because everything needed to run it is included with Pantella and it's the easiest to run in general.
- <b>xVASynth</b>(<b style="color:green">Also Available for Mantella</b>) is a TTS that uses the xVASynth engine to generate voices. It's a bit more complicated to set up than the other TTSes, but it's a very good TTS that can run on CPU or GPU fast enough to actually use, and it's the most powerful and flexible TTS available for Pantella. Training new voices does required a really decent GPU, but it's possible to train new voices with xVASynth and use them in Pantella pretty easily if you have the hardware.
- <b>xTTS 2</b>(<b style="color:green">Also Available for Mantella</b>) is a really good TTS for human sounding voices, but it struggles for dragons, robots, etc. It also is basically unusable on CPU and requires an additional 4GB of VRAM usage on top of Skyrim to run it. And it's slower than xVASynth and PiperTTS. But for the voices it's better for, it's a <b>lot</b> better than xVASynth or PiperTTS. It can be sampled on a short sample between 5-10 seconds with decent quality. It also has an English accent by default, but you can actually change the accent to any of the other supported languages in the settings and override specific characters/races to use specific accents with the prompt_style/character JSON files. 
- <b>StyleTTS2</b> is very similar to xTTS 2, but it's a bit more robotic sounding and has pronounciation issues sometimes. But higher pitch voices, like some of the female voices in Skyrim, sound a bit better with StyleTTS2 than xTTS 2. It's also a bit faster than xTTS 2, and doesn't require as much VRAM, hovering closer to 3GB of usage. It can be sampled on a short sample between 15-25 seconds with decent quality.
- <b>ChatTTS</b>(<b style="color:blue">Experimental</b>) is a relatively new TTS that is fairly unstable in my testing, but sounds really good and has the capability to laugh. The developers were actively working on it while I was adding support for it, and I built my support around a specific dev branch commit that I knew worked. But I hope over time it will become more stable and more feature complete. It's also the only TTS that can laugh, which is pretty cool I think, and they have emotion control on the roadmap as well. It can be sampled on a short sample between 5-15 seconds with decent quality, but the sample requires a written transcription and it has a specific format it likes to use. Some samples I've tried just outright refused to output any voices, so not quite consistent. There's a basic formatter built in, but I don't think it's the final formatter it will use long term, it's just what I got working that seems okay so far.
- <b>ParlerTTS</b>(<b style="color:blue">Experimental</b>) A TTS from Huggingface. It's a bit of a stange one, this TTS doesn't require a voice sample to make a new voice, it requires a text description of the voice you want it to sound like. Including stuff like "Noisy audio" "Clear audio", etc. So Example: "A voice that sounds like a young woman with a clear voice and a slight accent". It's a bit of a strange one, but I could see it being useful if someone wanted to add and customize the voice for a custom NPC without having to go find a clear good quality voice sample of the voice they want to use.
- <b>F5-TTS</b> is a new diffusion based TTS that was released alongside E2 TTS. It only requires like 1-1.5GB of VRAM, and sounds as good or better than xTTS for a lot of voices. It's about the same speed, maybe a little slower, but I could see a few characters getting this one over xTTS or StyleTTS2. It can be sampled on a short sample between 10-15 seconds with decent quality. F5 sounds less robotic than E2.
- <b>E2-TTS</b> is a new Unet based TTS that was released alongside F5 TTS. It only requires like 1-1.5GB of VRAM, and sounds as good or better than xTTS for a lot of voices. It's about the same speed, maybe a little slower than F5-TTS, but I could see a few characters getting this one over xTTS or StyleTTS2. It can be sampled on a short sample between 10-15 seconds with decent quality. E2 sounds more robotic than F5.
- <b>OuteTTS</b>(<b style="color:blue">Experimental</b>) "is an experimental text-to-speech model that uses a pure language modeling approach to generate speech". It requires around 5-6GB of VRAM, and--providing it actually generates a voiceline--sounds worse than StyleTTS and xTTS overall. Would likely need a finetune to be usable. It's also a little slower. I view this more as a proof of concept than a usable TTS at this time.
- <b>GPT-SoVITS</b> is a Chinese based TTS/voice conversion model that's *very* good for the compute required for it. It only requires 1GB of VRAM, and sounds <i>fantastic</i> on a lot of voices. Anything with a heavy accent seems to be a struggle for it, like Nords and some of the Elves. And it has some pronunciation issues at times. But for the voices and words it's good at, it's genuinely unparalleled in the local space in my opinion and easily surpasses xTTS for those voices.

# TTS Modules
TTS modules are how Pantella loads TTS modules and uses them to synthesize audio. TTS modules are used to synthesize audio for the player. They are used to create the audio for the player's character to speak. TTS modules have the following methods:

- `__init__(self, conversation_manager)`: Initializes the TTS module.
- `speaker_wavs_folders`: Returns a list of the speaker wavs folders.
- `language`: Returns the language of the TTS module.
- `convert_to_16bit(self, input_file, output_file=None, override_sample_rate=None)`: Converts an audio file to 16-bit.
- `voices(self)`: Returns a list of available voices.
- `get_speaker_wav_path(self, voice_model)`: Returns the path to the wav file for a voice model.
- `get_valid_voice_model(self, character_or_voice_model, crashable=None, multi_tts=True, log=True)`: Returns the valid voice model for the character.
- `change_voice(self, character)`: Changes the voice of the TTS to the voice model specified in the character object.
- `_synthesize(self, voiceline, character, aggro=0)`: Synthesizes the text passed as a parameter with the voice model specified in the character object. This is the method you should be changing in your TTS module.
- `synthesize(self, voiceline, character, aggro=0)`: The generic wrapper method for `_synthesize` that synthesizes the audio for the character specified using TTS. This is not the method you should be changing in your TTS module.
- `run_command(self, command)`: Runs a command in the command prompt. This is used to run FaceFXWrapper to generate lip files typically.
- `check_face_fx_wrapper(self)`: Checks if FaceFXWrapper is installed and FonixData.cdf exists in the same directory as the script.
- `lip_gen(self, voiceline, final_voiceline_file)`: Generates a lip file using FaceFXWrapper and FonixData.cdf.
- `debug(self, final_voiceline_file)`: Plays the voiceline from the script if debug_mode is enabled.
- `play_voiceline(self, final_voiceline_file, volume=0.5)`: Plays the voiceline from the script if debug_mode is enabled.
- `_say(self, voiceline, voice_model="Female Sultry", volume=0.5)`: Says a voiceline for the voice model specified using the TTS. This is not a method you should be changing in your TTS module.
- `default_voice_model_settings`: Returns the default voice model settings for the selected TTS module.
- `voice_model_settings_path`: Returns the path to the voice model settings for the selected TTS module.
- `voice_model_settings`: Returns the voice model settings for the selected TTS module for the specified voice model.

The `synthesize` method is the generic wrapper method for `_synthesize` that synthesizes the audio for the character specified using TTS. The `synthesize` is not the method you should be changing in your TTS module. The `_synthesize` method is the method you should be changing in your TTS module. The `_synthesize` method synthesizes the text passed as a parameter with the voice model specified in the character object.

## Method Details
### `__init__(self, conversation_manager)` Method
Initializes the TTS module. The `conversation_manager` parameter is the conversation manager that the TTS module is associated with. When creating a new TTS module, you should call the parent class's `__init__` method to ensure that the TTS module is initialized.

### `speaker_wavs_folders` Property
Returns a list of the speaker wavs folders. This method returns a list of the speaker wavs folders for the current game.

### `language` Property
Returns the language of the TTS module. This method returns the language of the TTS module.

### `convert_to_16bit(self, input_file, output_file=None, override_sample_rate=None)` Method
Converts an audio file to 16-bit. This method converts an audio file to 16-bit.

### `voices(self)` Method
Returns a list of available voices. This method returns a list of available voices for the current game.

### `get_speaker_wav_path(self, voice_model)` Method
Returns the path to the wav file for a voice model. This method returns the path to the wav file for a voice model if it exists.

### `get_valid_voice_model(self, character_or_voice_model, crashable=None, multi_tts=True, log=True)` Method
Returns the valid voice model for the character. This method returns the valid voice model for the character from the available voices.

### `change_voice(self, character)` Method
Changes the voice of the TTS to the voice model specified in the character object. This method changes the voice of the TTS to the voice model specified in the character object.

### `_synthesize(self, voiceline, character, aggro=0)` Method
Synthesizes the text passed as a parameter with the voice model specified in the character object. This method synthesizes the text passed as a parameter with the voice model specified in the character object.

### `synthesize(self, voiceline, character, aggro=0)` Method
The generic wrapper method for `_synthesize` that synthesizes the audio for the character specified using TTS. This method synthesizes the audio for the character specified using TTS.

### `run_command(self, command)` Method
Runs a command in the command prompt. This method runs a command in the command prompt.

### `check_face_fx_wrapper(self)` Method
Checks if FaceFXWrapper is installed and FonixData.cdf exists in the same directory as the script. This method checks if FaceFXWrapper is installed and FonixData.cdf exists in the same directory as the script.

### `lip_gen(self, voiceline, final_voiceline_file)` Method
Generates a lip file using FaceFXWrapper and FonixData.cdf. This method generates a lip file using FaceFXWrapper and FonixData.cdf.

### `debug(self, final_voiceline_file)` Method
Plays the voiceline from the script if debug_mode is enabled. This method plays the voiceline from the script if debug_mode is enabled.

### `play_voiceline(self, final_voiceline_file, volume=0.5)` Method
Plays the voiceline from the script if debug_mode is enabled. This method plays the voiceline from the script if debug_mode is enabled.

### `_say(self, voiceline, voice_model="Female Sultry", volume=0.5)` Method
Says a voiceline for the voice model specified using the TTS. This method says a voiceline for the voice model specified using the TTS.

### `default_voice_model_settings` Property
Returns the default voice model settings for the selected TTS module. This method returns the default voice model settings for the selected TTS module.

### `voice_model_settings_path(self, voice_model)` Method
Returns the path to the voice model settings for the selected TTS module. This method returns the path to the voice model settings for the selected TTS module.

### `voice_model_settings(self, voice_model)` Method
Returns the voice model settings for the selected TTS module for the specified voice model. This method returns the voice model settings for the selected TTS module for the specified voice model.

## Inheriting from the Base TTS Module
When creating a new TTS module, you should inherit from the base TTS module. This allows you to use the methods and properties defined in the base TTS module. To inherit from the base TTS module, you should use the following code:

```python
from src.logging import logging
logging.info("Importing example_tts.py")
import src.tts_types.base_tts as base_tts
# Other imports...
logging.info("Imported example_tts.py")

tts_slug = "example_tts"

class Synthesizer(base_tts.base_Synthesizer):
    def __init__(self, conversation_manager):
        super().__init__(conversation_manager)
        self.tts_slug = tts_slug
        # Other initialization code...
        logging.info(f"Initializing {self.tts_slug}...")
        logging.info(f"Initialized {self.tts_slug}")

    @property
    def default_voice_model_settings(self):
        """Return the default settings for the voice model"""
        # Return the default voice model settings for the selected TTS module
        return {
            "transcription:": "The transcription for the voice model sample if this uses voice cloning that requires transcriptions",
            # Other default voice model settings...
        }

    def _synthesize(self, voiceline, voice_model, voiceline_location, aggro=0):
        # Synthesize the audio for the character specified using the TTS
        # This is the method you should be changing in your TTS module
        voice_model_settings = self.voice_model_settings(voice_model)
        # Other code...
        logging.info(f"Synthesizing voiceline: {voiceline}")
        logging.info(f"Using voice model: {voice_model}")
        logging.info(f"Voiceline Location: {voiceline_location}")
        # Other code...
        logging.info(f"Synthesized voiceline: {voiceline}")
    
    # Other methods...
```