---
api_specs:
- filename: meettempi-com-api-openapi.json
  format: json
  label: Tempi API API
  slug: tempi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meettempi-com/openapi/_original/meettempi-com-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: including through automated booking beyond normal use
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
    llms_txt_url: https://meettempi.com/llms.txt
    x-probed: https://meettempi.com
  train_ai:
    stance: prohibited
    text: We don’t sell it or use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: meettempi-com
provenance_date: '2026-11-10'
provider_name: meettempi-com
provider_slug: meettempi-com
slug: meettempi-com-ai-preferences
source_date: '2026-11-10'
source_filename: meettempi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://meettempi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: meettempi-com\naid: meettempi-com\nurl: https://meettempi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t sell it or use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: including through automated booking beyond normal use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://meettempi.com/llms.txt\n \
  \ x-probed: https://meettempi.com\n"
source_yaml_url: https://artifacts.apis.io/meettempi-com/ai-preferences/meettempi-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from meettempi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Scheduling
- Artificial Intelligence
- Calendar
- Collaboration
---
