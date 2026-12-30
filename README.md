# AI models benchmarks

The same prompt, given to different models, with the results published as they came out.

**[View the comparison](https://mktawileh.github.io/ai-models-benchmarks/)**

## Landing page with a playable game (30 December 2026)

| | Claude Opus 5.6 | DeepSeek Flash v4.1 (1214) |
|---|---|---|
| Effort | low | max |
| Tool | Claude Code | opencode |
| Time | 14m 8s | 36m 1s |
| Cost | $2.20 (calculated at API list price) | $0.30 (reported by opencode) |
| Input tokens, not cached | 18 | 73,802 |
| Input tokens, written to cache | 125,174 | 0 |
| Input tokens, read from cache | 769,175 | 34,337,920 |
| Output tokens | 52,282 (includes reasoning) | 106,186 |
| Reasoning tokens | in output | 197,168 |
| Total tokens | 946,649 | 34,715,076 |
| Final context size | 125,791 | 370,602 |
| Model requests | 9 | 124 |
| File size | 57.6 KB | 195.9 KB |
| Result | [Play](https://mktawileh.github.io/ai-models-benchmarks/claude/) | [Play](https://mktawileh.github.io/ai-models-benchmarks/deepseek/) |

This is one run per model, with different effort settings and different tools, so treat it as an example and not a ranking.

## Files

- `claude/index.html` and `deepseek/index.html`: the unedited model output
- `prompt.txt`: the exact prompt
- `results.json`: the raw numbers
- `index.html`: the comparison page
