# English Grammar Chatbot

A simple interactive chatbot designed to help users improve their English grammar by checking subject-verb agreement and proper usage of the verb "to be". The project leverages **Python** for the user interface and **Prolog** for the rule-based logic engine.

## Features
- **Grammar Correction:** Automatically identifies and corrects common grammatical errors in English sentences.
- **Subject-Verb Agreement:** Validates if the verb conjugation matches the subject (e.g., *I go* vs. *He goes*).
- **"To Be" Verb Validation:** Ensures correct usage of *am*, *is*, and *are*.
- **Pronoun Correction:** Suggests corrections for incorrect subject pronouns (e.g., changing *Me* to *I*).
- **Interactive Feedback:** Provides explanations for why a sentence was corrected.

## Technology Stack
- **Python:** Used for the main interaction loop and input processing.
- **Prolog (SWI-Prolog):** Handles the grammar rules, facts, and logic for sentence validation.
- **PySwip:** A Python library that enables seamless integration with SWI-Prolog.

## Project Structure
- `chatbot_interaction.py`: The entry point of the application. Handles user input and displays feedback.
- `grammar_correction.pl`: The Prolog knowledge base containing grammar rules and facts.

##  Contributors
This project was developed by:
* **Nida Elvin Mertoğlu** - [NidaElvinMertoglu](https://github.com/NidaElvinMertoglu)
* **Ecem Şimşek** - [simsekecem](https://github.com/simsekecem)
