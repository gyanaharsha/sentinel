# Sentinel

Checks whether a password has appeared in a known data breach, without sending the password anywhere.

Try it: https://gyanaharsha.github.io/sentinel/

## How the check works

1. The browser hashes the password with SHA-1.
2. It sends the first 5 of the 40 hash characters to the [Have I Been Pwned](https://haveibeenpwned.com/Passwords) range API.
3. The API returns every leaked hash that starts with those 5 characters, and the browser looks for a match.

Hundreds of leaked passwords share any 5-character prefix, so the service cannot tell which one was checked. This is called k-anonymity. The request also asks for padding, so the size of the reply gives nothing away.

SHA-1 is broken for collision resistance, but this check does not rely on that. The breach data is published as SHA-1 hashes, so the lookup has to use the same.

## What else it does

- Estimates strength from length and character set, and warns about years, keyboard runs and repeated characters. The time to guess assumes 10 billion guesses a second.
- Charts how often the passwords in the returned group were seen in breaches.
- Generates passwords with `crypto.getRandomValues`, using rejection sampling so that every character is equally likely.

The advice follows NIST SP 800-63B revision 4: length first, no forced symbols, and reject known leaked passwords.

## Run it

Everything is in `index.html`. There is no build step.

```
python3 -m http.server 8000
```

Open http://localhost:8000. The Web Crypto API needs https or localhost.

## Limits

- The strength estimate treats the password as random, so it is too generous to words and names. The warnings cover only some of that.
- A password that is not in the breach data can still be weak.
