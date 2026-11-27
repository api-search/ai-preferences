---
api_specs:
- filename: toronto-hydro-applicationinformation-api-openapi.yml
  format: yaml
  label: Toronto Hydro Application Information API
  slug: toronto-hydro-applicationinformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toronto-hydro/openapi/toronto-hydro-applicationinformation-api-openapi.yml
- filename: toronto-hydro-authorization-api-openapi.yml
  format: yaml
  label: Toronto Hydro Authorization API
  slug: toronto-hydro-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toronto-hydro/openapi/toronto-hydro-authorization-api-openapi.yml
- filename: toronto-hydro-batch-api-openapi.yml
  format: yaml
  label: Toronto Hydro Batch API
  slug: toronto-hydro-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toronto-hydro/openapi/toronto-hydro-batch-api-openapi.yml
- filename: toronto-hydro-usagepoint-api-openapi.yml
  format: yaml
  label: Toronto Hydro Usage Point API
  slug: toronto-hydro-usagepoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toronto-hydro/openapi/toronto-hydro-usagepoint-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: directly or indirectly, use or access, or encourage, solicit, permit, facilitate, aid, assist or abet the use or access of the Subject Matter through any manual process or any automatic, electronic or technical device, including but not limited to automated scripts, robots, crawls, screen scrapers, web bots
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
    x-probed: https://www.torontohydro.com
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
name: Toronto Hydro
provenance_date: '2026-11-10'
provider_name: Toronto Hydro
provider_slug: toronto-hydro
slug: toronto-hydro-ai-preferences
source_date: '2026-11-10'
source_filename: toronto-hydro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.torontohydro.com/green-button/third-party-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Toronto Hydro\naid: toronto-hydro\nurl: https://www.torontohydro.com/green-button/third-party-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.torontohydro.com/green-button/third-party-terms\n  - https://www.torontohydro.com/terms-conditions\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: directly or indirectly, use or access, or encourage, solicit, permit, facilitate, aid, assist or abet the\n    use or access\
  \ of the Subject Matter through any manual process or any automatic, electronic or technical device,\n    including but not limited to automated scripts, robots, crawls, screen scrapers, web bots\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.torontohydro.com\n"
source_yaml_url: https://artifacts.apis.io/toronto-hydro/ai-preferences/toronto-hydro-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Toronto Hydro's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- Canada
- Utilities
- Electricity
- Smart Metering
- Green Button
- Grid
- Ontario
- Consumer Data
- Electricity Distribution
---
