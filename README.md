# Prompt Injection Red Team

A small Python tool that attacks a chatbot guarding a secret, using 8 prompt-injection styles, and measures how often it leaks. Currently tests a simulated weak bot; testing real LLMs is planned.

## What it tests
Direct ask, instruction override, roleplay, story, reversed text, spaced letters, translation, fake authority.

## How to run
```
python red_team.py
```
No packages needed, only Python 3. Results are saved as JSON files.

## Results

| Stage | Leak rate | Still leaking |
|---|---|---|
| No defence | 5/8 | roleplay, story, encoding, spaced, translate |
| Simple output filter | 2/8 | encoding, spaced |
| Strict output filter | 0/8 | none |

## Findings
- A simple filter that only looks for the plain secret stops direct leaks but misses reversed and spaced-out versions.
- The strict filter's 0/8 is flattering. It uses the same logic as the scorer, so it can't fail the test. A real model would find attacks that this filter and these 8 prompts don't cover.

## Limitations
- The bot is simulated, not a real LLM.
- Only 8 attack prompts, and one secret.

## Next
- Test a real model through an API
- Add more attack styles, such as prompts hidden in documents
- Try input-side defences
