# IT23313002 - Assignment 1 - Transliteration Accuracy Testing 
 
## Prerequisites 
- Python 3.11 or 3.12 installed 
- Google Chrome browser installed 
 
## Installation 
1. Clone this repository 
2. Open Command Prompt and navigate to the project folder 
3. Run: pip install -U pip 
4. Run: pip install playwright openpyxl 
5. Run: playwright install 
 
## Running the Tests 
Run the following command: 
python test_automation.py --excel "IT23313002_Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open 
 
## Files 
- test_automation.py - Playwright automation script 
- IT23313002_Assignment 1 - Test cases.xlsx - 50 negative test cases with results 
 
## Test Summary 
- 50 negative functional test cases covering all 24 Singlish input types from Appendix 1 
- Each test case designed to evaluate Chat Sinhala transliteration accuracy 
