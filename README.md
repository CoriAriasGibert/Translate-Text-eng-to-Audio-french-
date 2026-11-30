# English-to-French Text & Speech Translator

A Python pipeline that translates English text into French using Hugging Face Transformers, exports the translated text to a `.txt` file, and synthesizes natural-sounding French audio (`.mp3`) via IBM Watson Text to Speech.

> **Security Note:** Before pushing this code to a public repository, replace the hardcoded IBM Watson `apikey` and `url` with environment variables (e.g., using `os.getenv()`) and regenerate your IBM Cloud API key if it has already been exposed.

## Features

- **Neural Machine Translation:** Translates English input strings into French using Hugging Face's `translation_en_to_fr` pipeline.
- **Text File Export:** Cleans and saves the translated text locally to `resultsTranslate.txt`.
- **Text-to-Speech Synthesis:** Converts the translated French text into an `.mp3` audio file (`resultsTranslate.mp3`) using IBM Watson's `fr-FR_NicolasV3Voice`.

## Prerequisites

- Python 3.7+
- An active [IBM Cloud](https://cloud.ibm.com/) account with a **Text to Speech** service instance (API Key and Service URL).

## Installation

Install PyTorch, Hugging Face Transformers, and the IBM Watson SDK:

```bash
pip3 install torch torchvision torchaudio
pip install ibm_watson transformers ipywidgets gradio --upgrade

```

## Configuration

Set up your IBM Watson credentials in your environment or script:

```python
import os
from ibm_watson import TextToSpeechV1
from ibm_cloud_sdk_core.authenticators import IAMAuthenticator

url = os.getenv("IBM_TTS_URL", "YOUR_IBM_WATSON_SERVICE_URL")
apikey = os.getenv("IBM_TTS_APIKEY", "YOUR_IBM_WATSON_API_KEY")

authenticator = IAMAuthenticator(apikey)
tts = TextToSpeechV1(authenticator=authenticator)
tts.set_service_url(url)

```

## Usage

1. **Translate English text to French and save to file:**
```python
from transformers import pipeline

translation_pipeline = pipeline('translation_en_to_fr')
results_translate = translation_pipeline('Hello. How are You?')
translated_text = str(results_translate[0]['translation_text'])

with open("resultsTranslate.txt", "w", encoding="utf-8") as f:
    f.write(translated_text)

```


2. **Read, sanitize, and synthesize the text into MP3 audio:**
```python
with open("resultsTranslate.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()

clean_text = ''.join(
    line.replace('\n', ' ').replace('\xa0', ' ') for line in lines
)

with open("resultsTranslate.mp3", "wb") as audio_file:
    res = tts.synthesize(
        clean_text,
        accept='audio/mp3',
        voice='fr-FR_NicolasV3Voice'
    ).get_result()
    audio_file.write(res.content)

```



## Output Files

* `resultsTranslate.txt` — Plain-text file containing the French translation.
* `resultsTranslate.mp3` — Synthesized French audio recording of the translated text.

```

```
