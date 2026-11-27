---
api_specs:
- filename: ampworth-com-calculators-api-openapi.yml
  format: yaml
  label: ampworth-com Calculators API
  slug: ampworth-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ampworth-com/openapi/ampworth-com-calculators-api-openapi.yml
- filename: ampworth-com-discovery-api-openapi.yml
  format: yaml
  label: ampworth-com Discovery API
  slug: ampworth-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ampworth-com/openapi/ampworth-com-discovery-api-openapi.yml
- filename: ampworth-com-documents-api-openapi.yml
  format: yaml
  label: ampworth-com Documents API
  slug: ampworth-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ampworth-com/openapi/ampworth-com-documents-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Requests are rate limited for each address. Don't try to get around the limit, overload the service or disrupt it for others.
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
    llms_txt_url: https://ampworth.com/llms.txt
    x-probed: https://ampworth.com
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
name: ampworth-com
provenance_date: '2026-11-09'
provider_name: ampworth-com
provider_slug: ampworth-com
slug: ampworth-com-ai-preferences
source_date: '2026-11-09'
source_filename: ampworth-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ampworth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ampworth-com\naid: ampworth-com\nurl: https://ampworth.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Requests are rate limited for each address. Don't try to get around the limit, overload the service or disrupt\n    it for others.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ampworth.com/llms.txt\n\
  \  x-probed: https://ampworth.com\n"
source_yaml_url: https://artifacts.apis.io/ampworth-com/ai-preferences/ampworth-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ampworth-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Heat Pumps
- Solar
- Batteries
- United Kingdom
---
