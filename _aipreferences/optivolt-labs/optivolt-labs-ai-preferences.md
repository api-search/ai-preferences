---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots/scrapers or unauthorized tools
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
    x-probed: https://www.optivolt.com
  train_ai:
    stance: prohibited
    text: nor may you hotlink to, train AI models on, or compile datasets from Optivolt Content.
  train_genai:
    stance: prohibited
    text: (including submitting screenshots or Service content to generative AI tools)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Optivolt Labs
provenance_date: '2026-11-10'
provider_name: Optivolt Labs
provider_slug: optivolt-labs
slug: optivolt-labs-ai-preferences
source_date: '2026-11-10'
source_filename: optivolt-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://optivolt.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Optivolt Labs\naid: optivolt-labs\nurl: https://optivolt.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: nor may you hotlink to, train AI models on, or compile datasets from Optivolt Content.\ntrain_genai:\n  stance: prohibited\n  text: (including submitting screenshots or Service content to generative AI tools)\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots/scrapers or unauthorized tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.optivolt.com\n"
source_yaml_url: https://artifacts.apis.io/optivolt-labs/ai-preferences/optivolt-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Optivolt Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Solar
- Energy
- Clean Energy
- Hardware
- Power Electronics
- Solar Monitoring
- IoT
- Battery Management
- Renewable Energy
- Software-as-a-Service
---
