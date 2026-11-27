---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: including by crawling Seller’s designated websites and accounts where authorized
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: discoverable by, and purchasable by, automated software agents and other similar buyers
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://zeroclick.ai/docs/llms.txt
    x-probed: https://zeroclick.ai
  train_ai:
    stance: prohibited
    text: use the Services, or any output derived from the Services, to develop or train any competing product or service or any machine learning or artificial intelligence system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zeroclick
provenance_date: '2026-11-10'
provider_name: Zeroclick
provider_slug: zeroclick
slug: zeroclick-ai-preferences
source_date: '2026-11-10'
source_filename: zeroclick-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zeroclick.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zeroclick\naid: zeroclick\nurl: https://zeroclick.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use the Services, or any output derived from the Services, to develop or train any competing product or\n    service or any machine learning or artificial intelligence system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: including by crawling Seller’s designated websites and accounts where authorized\n\
  agent_purchases:\n  stance: allowed\n  text: discoverable by, and purchasable by, automated software agents and other similar buyers\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zeroclick.ai/docs/llms.txt\n  x-probed: https://zeroclick.ai\n"
source_yaml_url: https://artifacts.apis.io/zeroclick/ai-preferences/zeroclick-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Zeroclick's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agentic Commerce
- Agentic Payments
- API Monetization
- x402
- Machine Payments Protocol
- Agent Identity
- Stripe
---
