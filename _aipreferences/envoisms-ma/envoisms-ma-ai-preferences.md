---
api_specs:
- filename: envoisms-ma-api-openapi.json
  format: json
  label: EnvoiSMS API API
  slug: envoisms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoisms-ma/openapi/_original/envoisms-ma-api-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Accounts flagged as fraudulent, synthetic, automated probes/bots, or attempting severe brand impersonation receive a successful API response (e.g. HTTP 200 OK or accepted status), but outbound messages are withheld (shadow-dropped)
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
    content_signals: true
    llms_txt_url: https://envoisms.ma/llms.txt
    x-probed: https://envoisms.ma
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
name: envoisms-ma
provenance_date: '2026-11-09'
provider_name: envoisms-ma
provider_slug: envoisms-ma
slug: envoisms-ma-ai-preferences
source_date: '2026-11-09'
source_filename: envoisms-ma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://envoisms.ma/en/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: envoisms-ma\naid: envoisms-ma\nurl: https://envoisms.ma/en/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Accounts flagged as fraudulent, synthetic, automated probes/bots, or attempting severe brand impersonation\n    receive a successful API response (e.g. HTTP 200 OK or accepted status), but outbound messages are withheld\n    (shadow-dropped)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://envoisms.ma/llms.txt\n  x-probed: https://envoisms.ma\n"
source_yaml_url: https://artifacts.apis.io/envoisms-ma/ai-preferences/envoisms-ma-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from envoisms-ma's own page on 2026-11-09.
synthetic: false
tags:
- Company
- SMS
- WhatsApp
- Messaging
- Morocco
- CPaaS
---
