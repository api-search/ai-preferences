---
api_specs:
- filename: stract-api-my-user-api-openapi.yml
  format: yaml
  label: Stract API My User API
  slug: stract-api-my-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stract-api/openapi/stract-api-my-user-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: allowed
    text: we may transmit documents and other data you submit to third-party large language model ("LLM") service providers for processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stract-api.com/llms.txt
    x-probed: https://stract-api.com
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
name: Stract API
provenance_date: '2026-11-10'
provider_name: Stract API
provider_slug: stract-api
slug: stract-api-ai-preferences
source_date: '2026-11-10'
source_filename: stract-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stract-api.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stract API\naid: stract-api\nurl: https://stract-api.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we may transmit documents and other data you submit to third-party large language model (\"LLM\") service\n    providers for processing.\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot,\
  \ script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://stract-api.com/llms.txt\n  x-probed: https://stract-api.com\n"
source_yaml_url: https://artifacts.apis.io/stract-api/ai-preferences/stract-api-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Stract API's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Document Processing
- Data Extraction
- Software-as-a-Service
---
