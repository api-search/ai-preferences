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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://assertion-ai.com
  train_ai:
    stance: conditional
    text: We will not use customer data to train models for other customers, or for our general commercial use, without your consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Assertion AI
provenance_date: '2026-11-09'
provider_name: Assertion AI
provider_slug: assertion-ai-com
slug: assertion-ai-com-ai-preferences
source_date: '2026-11-09'
source_filename: assertion-ai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assertion-ai.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Assertion AI\naid: assertion-ai-com\nurl: https://assertion-ai.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use customer data to train models for other customers, or for our general commercial use, without\n    your consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://assertion-ai.com\n"
source_yaml_url: https://artifacts.apis.io/assertion-ai-com/ai-preferences/assertion-ai-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Assertion AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- Collaboration
- LLM
- Productivity
---
