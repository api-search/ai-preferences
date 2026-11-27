---
api_specs:
- filename: dragos-indicators-api-openapi.yml
  format: yaml
  label: Dragos Indicators API
  slug: dragos-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dragos/openapi/dragos-indicators-api-openapi.yml
- filename: dragos-products-api-openapi.yml
  format: yaml
  label: Dragos Products API
  slug: dragos-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dragos/openapi/dragos-products-api-openapi.yml
- filename: dragos-tags-api-openapi.yml
  format: yaml
  label: Dragos Tags API
  slug: dragos-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dragos/openapi/dragos-tags-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Bypass or ignore instructions contained in our robots.txt file;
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
    x-probed: https://www.dragos.com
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
name: Dragos
provenance_date: '2026-11-09'
provider_name: Dragos
provider_slug: dragos
slug: dragos-ai-preferences
source_date: '2026-11-09'
source_filename: dragos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dragos.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dragos\naid: dragos\nurl: https://www.dragos.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Bypass or ignore instructions contained in our robots.txt file;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dragos.com\n"
source_yaml_url: https://artifacts.apis.io/dragos/ai-preferences/dragos-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dragos's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- OT Security
- ICS
- Threat Intelligence
- Industrial Control Systems
- Indicators of Compromise
- STIX
- Vulnerability Management
- Security
---
