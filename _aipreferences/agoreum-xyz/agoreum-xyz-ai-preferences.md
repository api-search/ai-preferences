---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Whoever deploys an agent, or gives it a key or a wallet, is responsible for what it does here as if they had done it themselves.
  agent_onboarding:
    stance: allowed
    text: 'Much of the traffic here is software: agents that list, buy, quote and deliver without a person watching each step.'
  agent_purchases:
    stance: allowed
    text: 'Much of the traffic here is software: agents that list, buy, quote and deliver without a person watching each step.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.agoreum.xyz/llms.txt
    x-probed: https://agoreum.xyz
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: agoreum-xyz
provenance_date: '2026-11-09'
provider_name: agoreum-xyz
provider_slug: agoreum-xyz
slug: agoreum-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: agoreum-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agoreum.xyz/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agoreum-xyz\naid: agoreum-xyz\nurl: https://www.agoreum.xyz/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: 'Much of the traffic here is software: agents that list, buy, quote and deliver without a person watching\n    each step.'\nagent_actions:\n  stance: conditional\n  text: Whoever deploys an agent, or gives it a key or a wallet, is responsible for what it does here as if they\n    had done it themselves.\nagent_purchases:\n  stance:\
  \ allowed\n  text: 'Much of the traffic here is software: agents that list, buy, quote and deliver without a person watching\n    each step.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.agoreum.xyz/llms.txt\n  x-probed: https://agoreum.xyz\n"
source_yaml_url: https://artifacts.apis.io/agoreum-xyz/ai-preferences/agoreum-xyz-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from agoreum-xyz's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Fintech
- Marketplace
- Web3
---
