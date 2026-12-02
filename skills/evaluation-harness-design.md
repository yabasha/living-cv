# Evaluation harness design

[All skills](README.md)

I built an Arabic speech evaluation harness that takes reference transcripts and model outputs through the same normalization and scoring steps on every run. It reports both word and character error rates, so I can inspect what a change in the scoring rules actually did. I also used a separate evaluation runner in my Composable AI Stack template to flag regressions.

[Arabic speech evaluation code and examples](https://github.com/yabasha/arabic-stt-eval) · [Composable AI Stack template](https://github.com/yabasha/composable-ai-stack)
