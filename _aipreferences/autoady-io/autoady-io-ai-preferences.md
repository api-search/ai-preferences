---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means to access the Service beyond its intended functionality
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
    llms_txt_url: https://autoady.io/llms.txt
    x-probed: https://autoady.io
  train_ai:
    stance: prohibited
    text: We do not use your data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AutoAdy
provenance_date: '2026-11-09'
provider_name: AutoAdy
provider_slug: autoady-io
slug: autoady-io-ai-preferences
source_date: '2026-11-09'
source_filename: autoady-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.autoady.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AutoAdy\naid: autoady-io\nurl: https://www.autoady.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means to access the Service beyond its intended functionality\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://autoady.io/llms.txt\n\
  \  x-probed: https://autoady.io\n"
source_yaml_url: https://artifacts.apis.io/autoady-io/ai-preferences/autoady-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AutoAdy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Advertising
- Media Buying
- Marketing
---
