---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use automated scripts to collect information from, access, or otherwise interact with the Site;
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
    x-probed: https://www.reverbnation.com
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
name: ReverbNation
provenance_date: '2026-11-10'
provider_name: ReverbNation
provider_slug: reverbnation
slug: reverbnation-ai-preferences
source_date: '2026-11-10'
source_filename: reverbnation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.reverbnation.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ReverbNation\naid: reverbnation\nurl: https://www.reverbnation.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use automated scripts to collect information from, access, or otherwise interact with the Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.reverbnation.com\n"
source_yaml_url: https://artifacts.apis.io/reverbnation/ai-preferences/reverbnation-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ReverbNation's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Distribution
- Promotion
- Artists
- Platform
- Company
---
