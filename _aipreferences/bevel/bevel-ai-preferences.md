---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces;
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
    x-probed: https://www.bevel.health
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
name: Bevel
provenance_date: '2026-11-09'
provider_name: Bevel
provider_slug: bevel
slug: bevel-ai-preferences
source_date: '2026-11-09'
source_filename: bevel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bevel.health/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bevel\naid: bevel\nurl: https://www.bevel.health/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces;\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.bevel.health\n"
source_yaml_url: https://artifacts.apis.io/bevel/ai-preferences/bevel-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Bevel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health
- Wellness
- Wearables
- Health Data
- Fitness
- Artificial Intelligence
- Consumer Health
---
