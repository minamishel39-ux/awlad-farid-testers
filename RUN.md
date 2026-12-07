# Runs for Awlad Farid (أولاد فريد)

Repo copied from pierridotite/mobile-agent-testers (MIT). Free runners (public repo).
The model key lives in the `LLM_API_KEY` secret (free tier only, no card).

## Test the store site on phone browsers

```bash
gh workflow run agent-testers.yml \
  -f web_url=https://awladfarid.pages.dev \
  -f web_personas=salma \
  -f android_personas=none -f ios_personas=none \
  -f llm_base_url=https://openrouter.ai/api \
  -f model=<a :free model with image input>
```

`salma` is the Arabic (ar-EG, RTL) persona added for this shop. The shipped web personas
(tom, amelie, lena, arjun) can be added, but each one costs its own model requests.

Then decrypt the reports on the machine that holds the private key:

```bash
bash scripts/collect.sh <run id>
```

Free-model limits (OpenRouter, no credits purchased): 20 requests/minute, 50 requests/day,
shared by every :free model. One agent uses about 25-45 turns, so one persona per day.

## Secrets

- `LLM_API_KEY` - the free model key
- `ARTIFACT_PASSPHRASE` - encrypts the reports and screenshots
