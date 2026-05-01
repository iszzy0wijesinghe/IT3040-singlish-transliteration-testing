# Singlish to Sinhala Transliteration Testing

## Module
IT3040 – Software Testing & Quality Assurance

## Objective
This project evaluates the accuracy of a Singlish-to-Sinhala transliteration system by designing and executing 50 negative test cases.

## System Under Test
Pixelssuite Chat Translator
https://www.pixelssuite.com/chat-translator

## Testing Approach
- Designed 50 negative test cases covering informal Singlish inputs
- Categories include slang, spelling variations, English word insertions, emojis, URLs, email addresses, numbers, dates, and time formats
- Automated the execution using Playwright

## Automation Tools
- Python
- Playwright
- openpyxl

## How to Run

1. Install dependencies:

pip install playwright openpyxl
playwright install

2. Run the automation script:

python3 test_automation.py --excel "Assignment - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator"

## Results
All 50 test cases resulted in FAIL, demonstrating limitations of the transliteration system with real-world Singlish inputs.

## Files Included
- IT23207936.xlsx – Test cases and execution results
- test_automation.py – Automation script
- README.md – Project documentation

## Author
Isindu Wijesinghe - IT23207936
