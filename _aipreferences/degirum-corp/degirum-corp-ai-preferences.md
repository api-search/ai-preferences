---
api_specs:
- filename: degirum-corp-openapi-generated.yml
  format: yaml
  label: DeGirum Corp API
  slug: degirum-corp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/degirum-corp/openapi/_ae-authored/degirum-corp-openapi-generated.yml
claim_count: 3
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://degirum.com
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
name: DeGirum Corp
provenance_date: '2026-11-09'
provider_name: DeGirum Corp
provider_slug: degirum-corp
slug: degirum-corp-ai-preferences
source_date: '2026-11-09'
source_filename: degirum-corp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://degirum.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeGirum Corp\naid: degirum-corp\nurl: https://degirum.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make\
  \ purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://degirum.com\n"
source_yaml_url: https://artifacts.apis.io/degirum-corp/ai-preferences/degirum-corp-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from DeGirum Corp's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Development Tools
- Cloud
- Python SDK
- Ceased-Operations
---
