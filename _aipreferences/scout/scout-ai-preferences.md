---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means (such as bots or scrapers) to access the Site without written permission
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
    x-probed: https://scout.space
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
name: Scout
provenance_date: '2026-11-10'
provider_name: Scout
provider_slug: scout
slug: scout-ai-preferences
source_date: '2026-11-10'
source_filename: scout-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.scout.space/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scout\naid: scout\nurl: https://www.scout.space/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means (such as bots or scrapers) to access the Site without written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://scout.space\n"
source_yaml_url: https://artifacts.apis.io/scout/ai-preferences/scout-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Scout's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Space
- Aerospace
- Satellite
- Space Domain Awareness
- Defense
- Sensors
- Autonomy
---
