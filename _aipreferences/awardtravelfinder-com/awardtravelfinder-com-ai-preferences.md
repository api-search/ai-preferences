---
api_specs:
- filename: awardtravelfinder-com-agent-api-openapi.yml
  format: yaml
  label: Award Travel Finder Agent API
  slug: awardtravelfinder-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-agent-api-openapi.yml
- filename: awardtravelfinder-com-airlines-api-openapi.yml
  format: yaml
  label: Award Travel Finder Airlines API
  slug: awardtravelfinder-com-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-airlines-api-openapi.yml
- filename: awardtravelfinder-com-british-airways-admin-only-api-openapi.yml
  format: yaml
  label: Award Travel Finder British Airways (Admin Only) API
  slug: awardtravelfinder-com-british-airways-admin-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-british-airways-admin-only-api-openapi.yml
- filename: awardtravelfinder-com-cathay-pacific-api-openapi.yml
  format: yaml
  label: Award Travel Finder Cathay Pacific API
  slug: awardtravelfinder-com-cathay-pacific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-cathay-pacific-api-openapi.yml
- filename: awardtravelfinder-com-hotels-api-openapi.yml
  format: yaml
  label: Award Travel Finder Hotels API
  slug: awardtravelfinder-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-hotels-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: API and MCP access on non-enterprise plans is for personal, non-commercial use only.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our AI travel assistant generates suggestions, summaries and plans using large language models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://awardtravelfinder.com/llms.txt
    x-probed: https://awardtravelfinder.com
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
name: Award Travel Finder
provenance_date: '2026-11-09'
provider_name: Award Travel Finder
provider_slug: awardtravelfinder-com
slug: awardtravelfinder-com-ai-preferences
source_date: '2026-11-09'
source_filename: awardtravelfinder-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awardtravelfinder.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Award Travel Finder\naid: awardtravelfinder-com\nurl: https://awardtravelfinder.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our AI travel assistant generates suggestions, summaries and plans using large language models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: API and MCP access on non-enterprise plans is for personal, non-commercial use only.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://awardtravelfinder.com/llms.txt\n  x-probed: https://awardtravelfinder.com\n"
source_yaml_url: https://artifacts.apis.io/awardtravelfinder-com/ai-preferences/awardtravelfinder-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Award Travel Finder's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Awards
- Artificial Intelligence
- Flights
- Loyalty
---
