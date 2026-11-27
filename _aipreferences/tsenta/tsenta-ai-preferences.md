---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems (bots, scripts) to access the Services in ways not intended
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use your content to generate AI-powered suggestions and improvements (with your consent)
  signals:
    ai_txt_url: https://tsenta.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tsenta.com/llms.txt
    x-probed: https://tsenta.com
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
name: Tsenta
provenance_date: '2026-11-10'
provider_name: Tsenta
provider_slug: tsenta
slug: tsenta-ai-preferences
source_date: '2026-11-10'
source_filename: tsenta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tsenta.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tsenta\naid: tsenta\nurl: https://tsenta.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Use your content to generate AI-powered suggestions and improvements (with your consent)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems (bots, scripts) to access the Services in ways not intended\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://tsenta.com/ai.txt\n\
  \  llms_txt_url: https://tsenta.com/llms.txt\n  x-probed: https://tsenta.com\n"
source_yaml_url: https://artifacts.apis.io/tsenta/ai-preferences/tsenta-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Tsenta's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Job
- Recruiting
- Job Search
- AI Agents
- Automation
- Applicant Tracking
- Careers
- MCP
- Y Combinator
---
