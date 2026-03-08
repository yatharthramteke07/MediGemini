# AI Medicine Finder (Gemini)

A desktop GUI application that suggests common Indian OTC medicines based on symptoms, powered by Google's Gemini AI.

## Features

- Symptom-based medicine recommendations
- Age group selection (Adult / Child) for appropriate dosage forms (Tablet, Syrup, Gel)
- Clean, minimal Tkinter interface
- Powered by Gemini 2.5 Flash for fast responses

## Screenshots

![AI Health Assistant](screenshot.png)

## Prerequisites

- Python 3.10+
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ai-medicine-finder.git
   cd ai-medicine-finder
   ```

2. Install dependencies:
   ```bash
   pip install google-generativeai
   ```

3. Add your API key in `mediapi.py`:
   ```python
   genai.configure(api_key="YOUR_API_KEY_HERE")
   ```

## Usage

```bash
python mediapi.py
```

1. Select the age group (Adult or Child)
2. Enter symptoms in the text field
3. Click **Ask Gemini AI**
4. View the suggested OTC medicines

## Disclaimer

AI suggestions are for **informational purposes only**. Always consult a qualified doctor before taking any medication.

## License

MIT
