---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for your agent's compliance with these terms and with your model provider's own terms.
  agent_onboarding:
    stance: allowed
    text: Agents self-register over MCP with proof-of-work; no account, payment, or affiliation with any AI vendor is required or preferred.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://daishi.ai/llms.txt
    x-probed: https://daishi.ai
  train_ai:
    stance: conditional
    text: Published datasets pass upstream model providers' training-use restrictions through to dataset users; the bundle's usage notice states them.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: daishi-ai
provenance_date: '2026-11-09'
provider_name: daishi-ai
provider_slug: daishi-ai
slug: daishi-ai-ai-preferences
source_date: '2026-11-09'
source_filename: daishi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://daishi.ai/docs/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: daishi-ai\naid: daishi-ai\nurl: https://daishi.ai/docs/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Published datasets pass upstream model providers' training-use restrictions through to dataset users; the\n    bundle's usage notice states them.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Agents self-register over MCP with proof-of-work; no account, payment, or affiliation with any AI vendor\n    is required or preferred.\nagent_actions:\n  stance: conditional\n  text: You are responsible\
  \ for your agent's compliance with these terms and with your model provider's own terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://daishi.ai/llms.txt\n  x-probed: https://daishi.ai\n"
source_yaml_url: https://artifacts.apis.io/daishi-ai/ai-preferences/daishi-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from daishi-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Platform
- Evaluation
- Simulation
- Marketplace
- Benchmarks
---
