---
api_specs:
- filename: ayurak-com-openapi-generated.yml
  format: yaml
  label: ayurak-com API
  slug: ayurak-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayurak-com/openapi/_ae-authored/ayurak-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (h) Use automated tools (bots, scrapers) to access the Platform except through our documented APIs within your rate limits;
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
    x-probed: https://ayurak.com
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
name: ayurak-com
provenance_date: '2026-11-09'
provider_name: ayurak-com
provider_slug: ayurak-com
slug: ayurak-com-ai-preferences
source_date: '2026-11-09'
source_filename: ayurak-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ayurak.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ayurak-com\naid: ayurak-com\nurl: https://ayurak.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (h) Use automated tools (bots, scrapers) to access the Platform except through our documented APIs within\n    your rate limits;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://ayurak.com\n"
source_yaml_url: https://artifacts.apis.io/ayurak-com/ai-preferences/ayurak-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ayurak-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Security
- Healthcare
- Emergency Response
- Technology
---
