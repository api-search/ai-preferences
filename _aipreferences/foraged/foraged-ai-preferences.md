---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site or the Marketplace Offerings through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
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
    x-probed: https://www.foraged.com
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
name: Foraged
provenance_date: '2026-11-09'
provider_name: Foraged
provider_slug: foraged
slug: foraged-ai-preferences
source_date: '2026-11-09'
source_filename: foraged-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.foraged.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Foraged\naid: foraged\nurl: https://www.foraged.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site or the Marketplace Offerings through automated or non-human means, whether\n    through a bot, script or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.foraged.com\n"
source_yaml_url: https://artifacts.apis.io/foraged/ai-preferences/foraged-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Foraged's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Food
- E-Commerce
- Specialty Food
- Consumer
- Wild Food
---
