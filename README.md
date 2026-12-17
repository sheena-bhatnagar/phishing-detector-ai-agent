# Phishing Detector AI Agent — LLM-Based | Azure AI Foundry

AI Agent built in Azure AI Foundry that uses LLM reasoning to detect phishing emails, not rule-based blocking.

## What It Does
Analyzes email content and gives:
- VERDICT: PHISHING or SAFE
- Risk Score: 0-100
- Reason: Why it is phishing or safe

## Red Flags It Detects
- Fake domain (e.g. amaz0n instead of amazon)
- Urgent threat / Account will be blocked
- Suspicious link (.xyz, shortened links)
- Password / OTP request

## Tested Results
- Phishing email = 100/100 PHISHING
- Safe email = 5/100 SAFE

## Tech Used
- Azure AI Foundry
- AI Agent + Prompt Engineering
- CompTIA Security+ Concepts

## How It Works
1. User pastes email content
2. Agent analyzes with LLM reasoning
3. Agent returns VERDICT + Score + Reason

