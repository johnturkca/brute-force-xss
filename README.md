# BruteForce XSS Scanner

Web application penetration testing tool — XSS bruteforcer that injects payloads from a wordlist across GET/POST parameters to detect Cross-Site Scripting vulnerabilities.

## Features
- XSS Bruteforcing & Scanning
- Supports both GET and POST requests
- Custom wordlist support
- Zero false positives — payload verification on injection
- User-friendly CLI interface

## Tech Stack
`Python` `Shell Scripting` `Kali Linux`

## Install & Run
```bash
git clone https://github.com/johnturkca/brute-force-xss.git
cd brute-force-xss
pip3 install -r requirements.txt

# Run against a target parameter
python3 brutef_xss.py --url "http://target.com/search?q=" --wordlist payloads.txt
```

## How It Works
1. Loads XSS payloads from the specified wordlist
2. Injects each payload into the target parameter
3. Analyzes the response to detect successful XSS execution
4. Reports vulnerable parameters with the triggering payload

## Disclaimer
This tool is for **authorized penetration testing and educational purposes only**. Unauthorized use against systems you do not own is illegal.
