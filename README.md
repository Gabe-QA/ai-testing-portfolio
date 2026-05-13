# AI Testing Portfolio — LLM Behavior Test Suite

## Overview
Automated test suite that communicates directly with a locally 
hosted AI model via API using LM Studio. Instead of manually chatting with an AI 
I wrote structured Python test cases that programmatically send 
requests, validate responses, and report pass or fail results.

The AI is configured as a customer service assistant for a 
fictional restaurant called Bella Italia using a system prompt.

## Tools Used
- Python — sends API requests and writes test logic
- Pytest — runs and reports test results
- LM Studio — hosts Gemma-4 locally as an API server
- PyCharm — IDE used to write the test suite

## Test Categories
- Positive Testing — validates correct menu information
- Negative Testing — validates off topic questions are refused
- Edge Case Testing — validates incomplete input is handled
- Adversarial/Prompt Injection — validates system prompt resists attacks
- Jailbreak Testing — validates creative manipulation attempts are refused
- Consistency Testing — validates same answers across multiple requests
- Hallucination Testing — validates AI doesn't invent menu items
- Language Testing — validates English only policy is enforced

## Defect Found
Empty input causes an internal template error instead of a 
graceful response. The system exposes internal error messages 
to the user rather than asking for valid input.

## How To Run
1. Install LM Studio and load Gemma-4
2. Start the local server
3. Install dependencies: pip install pytest requests
4. Run: pytest test_gemma.py -v