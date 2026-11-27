---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: in a manner determined by Dynadot, in its absolute and sole discretion, as abusive of the API service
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
    llms_txt_url: https://www.dynadot.com/llms.txt
    x-probed: https://dynadot.com
  train_ai:
    stance: allowed
    text: to train, build and improve the accuracy of automated processing methods
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dynadot
provenance_date: '2026-11-09'
provider_name: Dynadot
provider_slug: dynadot
slug: dynadot-ai-preferences
source_date: '2026-11-09'
source_filename: dynadot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dynadot.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dynadot\naid: dynadot\nurl: https://www.dynadot.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: to train, build and improve the accuracy of automated processing methods\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: in a manner determined by Dynadot, in its absolute and sole discretion, as abusive of the API service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.dynadot.com/llms.txt\n  x-probed: https://dynadot.com\n"
source_yaml_url: https://artifacts.apis.io/dynadot/ai-preferences/dynadot-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Dynadot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Domain Registrar
- Marketplace
- DNS Management
- SSL
---
