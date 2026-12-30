# Exercise 03: Publish It

## Publish It

**Which job was hardest to adapt, and why:**
Head of Customer Success was the hardest, because the brief says nothing about the company but the structure asks for a company pitch. The AI filled the gap with "a Paris-based company" and "world-class", which the brief does not say.

**What I changed in the system prompt for the language version:**
I added a LANGUAGE block: English by default, and on request a Modern Standard Arabic version with the same facts, voice, sections and line order, with translated labels and technical names kept in English. posting.py sends each finished English posting back to be translated, so both versions have the same content, using 6 requests in total.
