The "Speech Recognition" [macro](Macros) condition transcribes the audio of an OBS source and lets you react to what is being said.  
It uses [whisper.cpp](https://github.com/ggerganov/whisper.cpp) and runs locally on your computer, so no audio is sent to any online service.

This condition is currently in beta.

## Requirements

* A Whisper model file in the GGML format.  
Models can be downloaded from https://huggingface.co/ggerganov/whisper.cpp (for example `ggml-base.bin`).  
Larger models are more accurate but slower.
* A CPU supporting AVX2. On CPUs without AVX2 the condition is not available.

## Check types

* **Any speech is detected for**: True if any speech is detected in the selected source.
* **contains phrase**: True if the transcript of the selected source contains the given phrase.
* **matches**: True if the transcript matches the given phrase.  
Enable the regular expression option to match patterns.

## Settings

* **Whisper model**: The path to the model file.
* **Audio buffer**: How much audio is collected before it is transcribed. Longer durations improve accuracy but increase the delay until a phrase is detected.

### Advanced settings

* **Threads**: The number of CPU threads used for transcription.
* **Use GPU**: Use the GPU for transcription, if supported.
* **Language**: The Whisper language code (for example `en`, `de` or `fr`) or `auto` to detect the language automatically.
* **Translate to English**: Translates non-English speech to English before it is compared. Useful when the phrase is written in English but the source speaks another language.
* **VAD energy threshold**: Audio below this level is treated as silence and not transcribed. Raise it if background noise is being transcribed.
* **Suppress non-speech tokens**: Removes tokens such as `[MUSIC]` or `(applause)`, which Whisper tends to insert for non-speech sounds.
* **No context**: Do not use the previous transcription as context for the next one. Prevents repetitions across buffer boundaries.
* **Retry uncertain results**: Transcribes the audio again when Whisper is not confident in the result. This can add several seconds of delay and is best left disabled unless you use a larger model.
* **Listen when source is muted**: Also transcribe the source while it is muted in OBS.

## Macro properties

The transcribed text is available as the [macro property](Macro-properties#speech-recognition) "Transcribed speech".  
For example, you can assign it to a [variable](Variables) and display it in a text source to show live subtitles.
