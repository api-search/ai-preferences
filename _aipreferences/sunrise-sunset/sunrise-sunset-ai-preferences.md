---
api_specs:
- filename: sunrise-sunset-sunrise-sunset-org-api-api-openapi.yml
  format: yaml
  label: Sunrise Sunset Sunrise Sunset.org API
  slug: sunrise-sunset-sunrise-sunset-org-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-sunset/openapi/sunrise-sunset-sunrise-sunset-org-api-api-openapi.yml
- filename: sunrise-sunset-json-api-openapi.yml
  format: yaml
  label: Sunrise Sunset JSON API
  slug: sunrise-sunset-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunrise-sunset/openapi/sunrise-sunset-json-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not use automated scripts or programs to extract data from this site.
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
    llms_txt_url: https://sunrise-sunset.org/llms.txt
    x-probed: https://sunrise-sunset.org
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
name: Sunrise Sunset
provenance_date: '2026-11-10'
provider_name: Sunrise Sunset
provider_slug: sunrise-sunset
slug: sunrise-sunset-ai-preferences
source_date: '2026-11-10'
source_filename: sunrise-sunset-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sunrise-sunset.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sunrise Sunset\naid: sunrise-sunset\nurl: https://sunrise-sunset.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not use automated scripts or programs to extract data from this site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sunrise-sunset.org/llms.txt\n  x-probed: https://sunrise-sunset.org\n"
source_yaml_url: https://artifacts.apis.io/sunrise-sunset/ai-preferences/sunrise-sunset-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sunrise Sunset's own page on 2026-11-10.
synthetic: false
tags:
- Sunrise
- Sunset
- Solar
- Astronomy
- Twilight
- Weather
- Geolocation
- Free
- Public APIs
---
