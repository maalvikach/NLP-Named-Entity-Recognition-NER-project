# Named Entity Recognition (NER) using NLP

## About the Project
This project uses Natural Language Processing (NLP) to identify named entities such as people, organizations, and locations from text. It is built using Python, spaCy, and Gradio with a simple interactive web interface.

## Technologies Used
- Python
- Natural Language Processing (NLP)
- spaCy
- Gradio

## Features
- Extracts named entities from text
- Identifies people, organizations, and locations
- Displays entity labels
- Provides a user-friendly web interface

## Installation

Install the required libraries:

```bash
pip install spacy gradio
python -m spacy download en_core_web_sm
```

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Run the application:

```bash
python app.py
```

4. Open the local URL displayed in the terminal.
5. Enter text to identify named entities.

## Example

**Input:**
```text
Sundar Pichai works at Google in California.
```

**Expected Output:**
- Sundar Pichai — PERSON
- Google — ORG
- California — GPE

## Run on Google Colab

You can also run this project in Google Colab by installing the required libraries and launching the Gradio interface with `share=True`.

## Future Improvements
- Support multiple languages
- Improve entity recognition accuracy
- Add entity highlighting
- Support document uploads

## License
This project is open-source and available for educational purposes.
