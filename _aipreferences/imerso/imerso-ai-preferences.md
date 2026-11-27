---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access Imerso Products through automated or non-human means, whether through a bot, script or otherwise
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
    x-probed: https://imerso.com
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
name: Imerso
provenance_date: '2026-11-09'
provider_name: Imerso
provider_slug: imerso
slug: imerso-ai-preferences
source_date: '2026-11-09'
source_filename: imerso-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.imerso.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Imerso\naid: imerso\nurl: https://www.imerso.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access Imerso Products through automated or non-human means, whether through a bot, script\n    or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://imerso.com\n"
source_yaml_url: https://artifacts.apis.io/imerso/ai-preferences/imerso-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Imerso's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- BIM
- Reality Capture
- 3D Scanning
- Digital Twin
- Quality Control
- Artificial Intelligence
---
