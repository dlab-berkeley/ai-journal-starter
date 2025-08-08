# Entry 01: Scraping StackOverflow with ChatGPT

**Tool Used:** ChatGPT 4 (web)  
**Date:** 2025-09-10  

## Prompt
> Write a Python script to scrape the top 5 questions tagged 'python' on StackOverflow.

## AI Output (code)
```python
import requests
from bs4 import BeautifulSoup

url = "https://stackoverflow.com/questions/tagged/python"
response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')
# ... more code ...
```

## What Worked
- Used `requests` and `BeautifulSoup` appropriately
- Script runs without crashing

## What Didn't
- Returned irrelevant content
- Didn't handle pagination

## Fixes
- Added user-agent header
- Narrowed selection using better CSS selectors

## Alternative Prompt
> Tried with Claude 3 — better handling of error conditions but verbose

## Reflection
The LLM output was helpful as a scaffold, but required domain knowledge to refine.