# Webhook processing

[All skills](README.md)

For the Stripe integration in my Composable AI Stack template, I worked through what happens when a payment event is delivered twice. The handler verifies the signature and records completion only after processing succeeds, so a retry can finish an interrupted event.

[Composable AI Stack template](https://github.com/yabasha/composable-ai-stack)
