---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Laurence will make automated bid adjustments to your campaigns based on our statistical models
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
    llms_txt_url: https://www.laurence.com/llms.txt
    x-probed: https://www.laurence.com
  train_ai:
    stance: conditional
    text: We may use anonymized, aggregated data derived from Your Data to improve our models and Service generally, provided that such data cannot be used to identify you, your products, or your business.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Laurence
provenance_date: '2026-11-09'
provider_name: Laurence
provider_slug: laurence
slug: laurence-ai-preferences
source_date: '2026-11-09'
source_filename: laurence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.laurence.com/eula
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Laurence\naid: laurence\nurl: https://www.laurence.com/eula\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may use anonymized, aggregated data derived from Your Data to improve our models and Service generally,\n    provided that such data cannot be used to identify you, your products, or your business.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Laurence will make automated bid adjustments to your campaigns based on our statistical models\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.laurence.com/llms.txt\n  x-probed: https://www.laurence.com\n"
source_yaml_url: https://artifacts.apis.io/laurence/ai-preferences/laurence-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Laurence's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Amazon
- E-Commerce
- Marketing
- Machine Learning
- Retail Media
- MCP
---
