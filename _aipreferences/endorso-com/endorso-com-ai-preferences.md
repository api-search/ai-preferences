---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Limits: 30 calls per minute and 1,000 per day per connection; we may change them. Don''t get around the limits, and don''t use the server to copy the catalogue in bulk.'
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
    llms_txt_url: https://endorso.com/llms.txt
    x-probed: https://endorso.com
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
name: Endorso
provenance_date: '2026-11-09'
provider_name: Endorso
provider_slug: endorso-com
slug: endorso-com-ai-preferences
source_date: '2026-11-09'
source_filename: endorso-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://endorso.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Endorso\naid: endorso-com\nurl: https://endorso.com/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Limits: 30 calls per minute and 1,000 per day per connection; we may change them. Don''t get around the\n    limits, and don''t use the server to copy the catalogue in bulk.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://endorso.com/llms.txt\n  x-probed: https://endorso.com\n"
source_yaml_url: https://artifacts.apis.io/endorso-com/ai-preferences/endorso-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Endorso's own page on 2026-11-09.
synthetic: false
tags:
- Affiliates
- E-Commerce
- Marketing
- Commissions
- Platform
---
