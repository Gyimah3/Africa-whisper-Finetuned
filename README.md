<h1 align="center">African Whisper: Enhanced ASR for African Languages</h1>

<p align="center">
  <a href="https://x.com/gideongyimah19">
    <img src="https://img.shields.io/twitter/follow/gideongyimah19?style=social" alt="Twitter">
  </a>
  <a href="https://github.com/Gyimah3/Africa-whisper-Finetuned/commits/">
    <img src="https://img.shields.io/github/last-commit/Gyimah3/Africa-whisper-Finetuned?" alt="Last commit">
  </a>
  <a href="https://github.com/Gyimah3/Africa-whisper-Finetuned/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Gyimah3/Africa-whisper-Finetuned?" alt="License">
  </a>
  <a href="https://huggingface.co/Gyimah3/whisper-small-finetuned">
    <img src="https://img.shields.io/badge/🤗%20Hugging%20Face-Model-blue" alt="Hugging Face Model">
  </a>
</p>

<p align="center">
    <img src= "logo_image.png" width="100">
</p>

## 🚀 Enhanced Version

This is an **improved and modernized** version of the original [African Whisper](https://github.com/KevKibe/African-Whisper) repository by [Kevin Kibe](https://github.com/KevKibe). This enhanced version addresses dependency issues and uses more recent package versions for better stability and performance.

### ✨ Key Improvements

- 🔧 **Updated Dependencies**: Resolved compatibility issues with modern package versions
- 🚀 **Enhanced Performance**: Optimized for better inference speed and accuracy  
- 🛡️ **Security Improvements**: Removed hardcoded secrets and enhanced security practices
- 📦 **Pre-trained Model**: Includes a fine-tuned model available on [Hugging Face](https://huggingface.co/Gyimah3/whisper-small-finetuned)
- 🐳 **Better Docker Support**: Improved containerization and deployment
- 📊 **Enhanced Monitoring**: Better integration with Weights & Biases

*Framework for seamless fine-tuning and deploying Whisper Model developed to advance Automatic Speech Recognition (ASR): translation and transcription capabilities for African languages*.

## 🚀 Quick Start

### Using the Pre-trained Model

```bash
# Install dependencies
pip install -r requirements.txt

# Use the fine-tuned model directly
python -c "
from transformers import WhisperProcessor, WhisperForConditionalGeneration
import torch

model_name = 'Gyimah3/whisper-small-finetuned'
processor = WhisperProcessor.from_pretrained(model_name)
model = WhisperForConditionalGeneration.from_pretrained(model_name)

print('Model loaded successfully!')
"
```

### Docker Deployment

```bash
# Build and run with Docker
docker build -t african-whisper .
docker run -p 8000:8000 african-whisper
```

## Features
  
- 🔧 **Fine-Tuning**: Fine-tune the [Whisper](https://huggingface.co/collections/openai/whisper-release-6501bba2cf999715fd953013) model on any audio dataset from Huggingface, e.g., [Mozilla's](https://huggingface.co/mozilla-foundation) Common Voice, [Fleurs](https://huggingface.co/datasets/google/fleurs), [LibriSpeech](https://huggingface.co/datasets/facebook/multilingual_librispeech), or your own custom private/public dataset etc

- 📊 **Metrics Monitoring**: View training run metrics on [Wandb](https://wandb.ai/).

- 🐳 **Production Deployment**: Seamlessly containerize and deploy the model inference endpoint for real-world applications.

- 🚀 **Model Optimization**: Utilize CTranslate2 for efficient model optimization, ensuring faster inference times.

- 📝 **Word-Level Transcriptions**: Produce detailed word-level transcriptions and translations, complete with timestamps.

- 🎙️ **Multi-Speaker Diarization**: Perform speaker identification and separation in multi-speaker audio using diarization techniques.

- 🔍 **Alignment Precision**: Improve transcription and translation accuracy by aligning outputs with Wav2vec models.

- 🛡️ **Reduced Hallucination**: Leverage Voice Activity Detection (VAD) to minimize hallucination and improve transcription clarity.
<br>
The framework implements the following papers:
<br>

1. [Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356) : Speech processing systems trained to predict large amounts of transcripts of audio on the internet scaled to 680,000 hours of multilingual and multitask supervision.

2. [WhisperX](https://arxiv.org/abs/2303.00747): Time-Accurate Speech Transcription of Long-Form Audio for time-accurate speech recognition with word-level timestamps. 

3. [Pyannote.audio](https://arxiv.org/abs/1911.01255): Neural building blocks for speaker diarization for advanced speaker diarization capabilities. 

4. [Efficient and High-Quality Neural Machine Translation with OpenNMT](https://arxiv.org/abs/1701.02810): Efficient neural machine translation and model acceleration.  

For more details, you can refer to the [Whisper ASR model paper](https://cdn.openai.com/papers/whisper.pdf).<br>

## 🎯 Pre-trained Model

We provide a fine-tuned Whisper model specifically optimized for African languages:

**Model**: [Gyimah3/whisper-small-finetuned](https://huggingface.co/Gyimah3/whisper-small-finetuned)

### Model Performance
- **Base Model**: openai/whisper-small
- **Training Data**: common_voice_16_1 dataset
- **Evaluation Results**:
  - eval_loss: 1.3883
  - eval_wer: 88.3854
  - eval_runtime: 940.6564
  - eval_samples_per_second: 0.702

### Usage
```python
from transformers import WhisperProcessor, WhisperForConditionalGeneration
import torch

# Load the fine-tuned model
model_name = "Gyimah3/whisper-small-finetuned"
processor = WhisperProcessor.from_pretrained(model_name)
model = WhisperForConditionalGeneration.from_pretrained(model_name)

# Use for inference
# Your audio processing code here
```

## Documentation
Refer to the [Documentation](https://kevkibe.github.io/African-Whisper/gettingstarted/) to get started with the original framework


## 🙏 Acknowledgments

This project is based on the original [African Whisper](https://github.com/KevKibe/African-Whisper) repository by [Kevin Kibe](https://github.com/KevKibe). We extend our gratitude to the original author for the foundational work.

## Contributing 
Contributions are welcome and encouraged.

Before contributing, please take a moment to review our [Contribution Guidelines](https://github.com/Gyimah3/Africa-whisper-Finetuned/blob/main/DOCS/CONTRIBUTING.md) for important information on how to contribute to this project.

If you're unsure about anything or need assistance, don't hesitate to reach out to us or open an issue to discuss your ideas.

We look forward to your contributions!

## License
This project is licensed under the MIT License - see the [LICENSE](https://github.com/Gyimah3/Africa-whisper-Finetuned/blob/main/LICENSE) file for details.

## Contact
- **Enhanced Version**: [Gideon Gyimah](https://github.com/Gyimah3) - [@gideongyimah19](https://x.com/gideongyimah19)
- **Original Author**: [Kevin Kibe](https://github.com/KevKibe) - keviinkibe@gmail.com

For any enquiries about this enhanced version, please reach out to [Gideon Gyimah](https://github.com/Gyimah3).
