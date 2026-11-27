---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (including bots, scrapers, or crawlers) to access the Services except through our published APIs.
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
    llms_txt_url: https://www.katalyzeai.com/llms.txt
    x-probed: https://katalyzeai.com
  train_ai:
    stance: conditional
    text: The Company will not use Customer Data to train, improve, or develop its general-purpose AI models unless you have provided explicit, written consent to do so.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Katalyze
provenance_date: '2026-11-09'
provider_name: Katalyze
provider_slug: katalyze
slug: katalyze-ai-preferences
source_date: '2026-11-09'
source_filename: katalyze-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.katalyzeai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Katalyze\naid: katalyze\nurl: https://www.katalyzeai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Company will not use Customer Data to train, improve, or develop its general-purpose AI models unless\n    you have provided explicit, written consent to do so.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (including bots, scrapers, or crawlers) to access the Services except through our published\n    APIs.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.katalyzeai.com/llms.txt\n  x-probed: https://katalyzeai.com\n"
source_yaml_url: https://artifacts.apis.io/katalyze/ai-preferences/katalyze-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Katalyze's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Life Sciences
- GxP
- Deviation Investigation
- Yield Optimization
- Raw Material Characterization
- Tech Transfer
- Document Intelligence
---
