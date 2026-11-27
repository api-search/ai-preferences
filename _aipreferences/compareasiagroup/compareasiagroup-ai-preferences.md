---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automatic computer code, process, program, robot, net crawler, spider, data processing, trawling or alternative
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: These AI Tools should be used for personal, lawful, non-commercial purposes only.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.moneyherogroup.com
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
name: Compareasiagroup
provenance_date: '2026-11-09'
provider_name: Compareasiagroup
provider_slug: compareasiagroup
slug: compareasiagroup-ai-preferences
source_date: '2026-11-09'
source_filename: compareasiagroup-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moneyherogroup.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Compareasiagroup\naid: compareasiagroup\nurl: https://www.moneyherogroup.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: These AI Tools should be used for personal, lawful, non-commercial purposes only.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automatic computer code, process, program, robot, net crawler, spider, data processing, trawling\n    or alternative\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.moneyherogroup.com\n"
source_yaml_url: https://artifacts.apis.io/compareasiagroup/ai-preferences/compareasiagroup-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Compareasiagroup's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Comparison
- Asia
- Fintech
---
