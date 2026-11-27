---
api_specs:
- filename: nexbid-dev-agent-api-openapi.yml
  format: yaml
  label: nexbid-dev Agent API
  slug: nexbid-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-agent-api-openapi.yml
- filename: nexbid-dev-attribution-api-openapi.yml
  format: yaml
  label: nexbid-dev Attribution API
  slug: nexbid-dev-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-attribution-api-openapi.yml
- filename: nexbid-dev-discovery-api-openapi.yml
  format: yaml
  label: nexbid-dev Discovery API
  slug: nexbid-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-discovery-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Intentionally overload the infrastructure (DDoS, unauthorized scraping)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The API may only be used for contextual URL analysis.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://nexbid.dev/llms.txt
    x-probed: https://nexbid.dev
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
name: nexbid-dev
provenance_date: '2026-11-10'
provider_name: nexbid-dev
provider_slug: nexbid-dev
slug: nexbid-dev-ai-preferences
source_date: '2026-11-10'
source_filename: nexbid-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nexbid.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: nexbid-dev\naid: nexbid-dev\nurl: https://nexbid.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The API may only be used for contextual URL analysis.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Intentionally overload the infrastructure (DDoS, unauthorized scraping)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://nexbid.dev/llms.txt\n\
  \  x-probed: https://nexbid.dev\n"
source_yaml_url: https://artifacts.apis.io/nexbid-dev/ai-preferences/nexbid-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from nexbid-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Commerce
- Advertising
- Switzerland
- Open Source
---
