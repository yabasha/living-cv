# Background jobs and queues

[All skills](README.md)

I built the Laravel job that fills missing metadata on my portfolio. A slow model call exposed a worker timeout, so I gave the job its own time limit and kept the article-text fallback in the same workflow.

[Portfolio publishing case study](../case-studies/portfolio-ai.md)
