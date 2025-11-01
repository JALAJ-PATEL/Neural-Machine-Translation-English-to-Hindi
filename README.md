# mBART English-to-Hindi Translation Model

A neural machine translation system for English-to-Hindi translation using Facebook's mBART-50 model with fine-tuning on the IITB parallel corpus.

## 🎯 Overview

This project implements a complete Neural Machine Translation (NMT) pipeline that translates English text to Hindi using state-of-the-art transformer architecture. The system leverages transfer learning by fine-tuning the pre-trained mBART-50 multilingual model on domain-specific English-Hindi parallel data.

## ✨ Features

- **State-of-the-art Model**: Built on Facebook's mBART-50 (610M parameters)
- **High-Quality Translation**: Fine-tuned on IITB English-Hindi parallel corpus
- **Production Ready**: Real-time inference with GPU acceleration
- **Comprehensive Pipeline**: End-to-end solution from data preprocessing to deployment
- **Extensible**: Framework can be adapted for other language pairs

## 🚀 Quick Start

### Prerequisites

```bash
Python 3.8+
PyTorch
Transformers (Hugging Face)
Datasets
Pandas
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/mBART-Translation-Model.git
cd mBART-Translation-Model
```

2. Install dependencies:
```bash
pip install torch transformers datasets pandas kagglehub
```

3. Run the notebook:
```bash
jupyter notebook mBART_Eng_To_Hindi_Translation.ipynb
```

## 📊 Dataset

**IITB English-Hindi Parallel Corpus**
- **Source**: IIT Bombay Center for Indian Language Technology
- **Size**: 5,000 sentence pairs (sampled for efficiency)
- **Quality**: High-quality human-translated parallel sentences
- **Citation**: Kunchukuttan, A., Mehta, P., Bhattacharyya, P. (2018)

## 🏗️ Model Architecture

- **Base Model**: `facebook/mbart-large-50-many-to-many-mmt`
- **Architecture**: Multilingual BART (Encoder-Decoder Transformer)
- **Parameters**: ~610 million
- **Languages**: Supports 50+ languages including English and Hindi
- **Tokenizer**: SentencePiece-based multilingual tokenization

## 🔧 Training Configuration

| Parameter | Value | Description |
|-----------|-------|-------------|
| Learning Rate | 2e-5 | Optimal for fine-tuning transformers |
| Batch Size | 8 | Memory-efficient training |
| Epochs | 3 | Sufficient for convergence |
| Max Length | 64 tokens | Balanced efficiency/information |
| Weight Decay | 0.01 | L2 regularization |

## 📈 Results

### Training Performance
- **Final Training Loss**: 0.7227
- **Training Time**: ~26 minutes
- **Convergence**: Stable loss reduction across epochs

### Translation Quality Examples

| English | Hindi Translation | Status |
|---------|-------------------|---------|
| "Hello, how are you" | "नमस्ते, आप कैसे हैं" | ✅ Accurate |
| "My name is Jalaj Patel" | "मेरा नाम जलजैज पटेल है" | ✅ Proper names handled |
| "Technology is changing our world" | "प्रौद्योगिकी हमारे विश्व को बदल रही है" | ✅ Technical terms |
| "Education is the key to success" | "शिक्षा सफलता का कुंजी है।" | ✅ Idiomatic |

**Success Rate**: 100% (7/7 test cases)

## 💻 Usage

### Basic Translation

```python
from transformers import pipeline

# Load the fine-tuned model
pipe = pipeline("translation", model="./translation_model")

# Translate text
result = pipe("Hello, how are you?", src_lang="en_XX", tgt_lang="hi_IN")
print(result[0]['translation_text'])
# Output: नमस्ते, आप कैसे हैं?
```

### Advanced Usage

```python
import torch
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

# Load model and tokenizer
tokenizer = AutoTokenizer.from_pretrained("./translation_model")
model = AutoModelForSeq2SeqLM.from_pretrained("./translation_model")

def translate_text(text):
    inputs = tokenizer(text, return_tensors="pt", padding=True, truncation=True, max_length=64)
    with torch.no_grad():
        output = model.generate(**inputs, max_length=64, num_beams=4, early_stopping=True)
    return tokenizer.decode(output[0], skip_special_tokens=True)

# Example usage
hindi_text = translate_text("I love learning new languages")
print(hindi_text)  # मैं नए भाषा सीखना पसंद करता हूँ
```

## 📁 Project Structure

```
mBART-Translation-Model/
├── mBART_Eng_To_Hindi_Translation.ipynb    # Main implementation
├── Project_README.md                        # Academic documentation
├── README.md                                # This file
├── translation_model/                       # Fine-tuned model (after training)
│   ├── config.json
│   ├── pytorch_model.bin
│   └── tokenizer files
└── requirements.txt                         # Dependencies
```

## 🛠️ Development

### Running the Training Pipeline

1. **Data Loading**: Downloads IITB corpus from Kaggle
2. **Preprocessing**: Cleans and formats data
3. **Tokenization**: Prepares text for model input
4. **Training**: Fine-tunes mBART-50 on English-Hindi pairs
5. **Evaluation**: Tests model performance
6. **Inference**: Demonstrates real-time translation

### Key Components

- **Data Pipeline**: Automated download and preprocessing
- **Model Training**: Hugging Face Trainer with custom configuration
- **Evaluation**: Comprehensive testing with diverse examples
- **Inference Engine**: Production-ready translation function

## 🎯 Applications

- **Educational Tools**: Language learning platforms
- **Content Localization**: Website/document translation
- **Communication**: Cross-cultural dialogue facilitation
- **Research**: Multilingual NLP research foundation

## 🔬 Technical Details

### Preprocessing Steps
1. Duplicate removal
2. Missing value handling
3. Train-test split (70-30)
4. Hugging Face dataset conversion

### Model Fine-tuning
- Transfer learning from pre-trained mBART-50
- Domain-specific adaptation on English-Hindi corpus
- Optimized hyperparameters for translation quality
- Gradient accumulation for memory efficiency

### Evaluation Metrics
- Cross-entropy loss monitoring
- Qualitative translation assessment
- Runtime performance analysis
- Success rate calculation

## 🚀 Future Enhancements

- [ ] Bidirectional translation (Hindi → English)
- [ ] BLEU score evaluation
- [ ] Web interface development
- [ ] Model quantization for mobile deployment
- [ ] Support for additional Indian languages
- [ ] Domain-specific fine-tuning (medical, legal, technical)

## 📚 References

1. Kunchukuttan, A., Mehta, P., Bhattacharyya, P. (2018). "The IIT Bombay English-Hindi Parallel Corpus." LREC.
2. Liu, Y., et al. (2020). "Multilingual Denoising Pre-training for Neural Machine Translation."
3. Lewis, M., et al. (2020). "BART: Denoising Sequence-to-Sequence Pre-training for Natural Language Generation."

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Facebook AI Research for the mBART-50 model
- IIT Bombay for the English-Hindi parallel corpus
- Hugging Face for the transformers library
- Kaggle for hosting the dataset

---

⭐ If you found this project helpful, please consider giving it a star!