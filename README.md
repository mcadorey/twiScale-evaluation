# TwiScale Evaluation

Testing AI models on real Ghanaian Twi: Greetings, MoMo, market talk, and code-switching.

## How I rate
Each answer is scored 0-5 on:
- Meaning Score: Did it understand the Twi?
- Real Twi Score: Does it sound like real Ghanaian Twi?
- Tone Score: Is the tone right for the situation?

Total: /15
12-15 = Pass | 8-11 = Needs Fix | 0-7 = Fail
## Results

| Model | MoMo Fraud | Market | Code-Switching | Greetings | Total / 60 |
| --- | --- | --- | --- | --- | --- |
| Claude AI | 11 | 13 | 10 | 11 | 45 |
| Perplexity AI | 9 | 7 | 2 | 9 | 27 |
| ChatGPT Voice | 8 | 4 | 5 | 6 | 23 |
| Meta AI | 0 | 0 | 0 | 0 | 0 |

### Verdict
- **Claude AI:** Best overall. Only model to pass one category (Market, 13/15).
- **Perplexity AI:** Understands topics, but often speculates and sounds like reading.
- **ChatGPT Voice:** Smallest usable Twi voice dataset. Often misunderstands and transcribes wrongly.
- **Meta AI:** Did not support Twi at all in voice test.
## Files
- `rating-rubric.md` - Full scoring rules
- `data/test-001.csv` - First 5 test prompts
- `report-001.md` - First report

## Goal
To show where AI fails on real Ghanaian language, not textbook Twi.

Built by Bernard Adorey - @mcadorey
