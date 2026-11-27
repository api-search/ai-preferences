---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Saffron's AI systems will analyze the session to generate automated scores, including attribution of human-written versus AI-generated code
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.trysaffron.ai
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
name: Saffron
provenance_date: '2026-11-10'
provider_name: Saffron
provider_slug: saffron
slug: saffron-ai-preferences
source_date: '2026-11-10'
source_filename: saffron-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trysaffron.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Saffron\naid: saffron\nurl: https://www.trysaffron.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Saffron's AI systems will analyze the session to generate automated scores, including attribution of human-written\n    versus AI-generated code\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.trysaffron.ai\n"
source_yaml_url: https://artifacts.apis.io/saffron/ai-preferences/saffron-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Saffron's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Hiring
- Technical Assessment
- Recruiting
- Artificial Intelligence
- Developer Tools
- Y Combinator
---
