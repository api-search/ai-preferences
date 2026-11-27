---
api_specs:
- filename: aviansuite-com-admin-api-openapi.yml
  format: yaml
  label: AvianSuite Admin API
  slug: aviansuite-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviansuite-com/openapi/aviansuite-com-admin-api-openapi.yml
- filename: aviansuite-com-events-api-openapi.yml
  format: yaml
  label: AvianSuite Events API
  slug: aviansuite-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviansuite-com/openapi/aviansuite-com-events-api-openapi.yml
- filename: aviansuite-com-health-api-openapi.yml
  format: yaml
  label: AvianSuite Health API
  slug: aviansuite-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviansuite-com/openapi/aviansuite-com-health-api-openapi.yml
- filename: aviansuite-com-refs-api-openapi.yml
  format: yaml
  label: AvianSuite Refs API
  slug: aviansuite-com-refs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviansuite-com/openapi/aviansuite-com-refs-api-openapi.yml
- filename: aviansuite-com-root-api-openapi.yml
  format: yaml
  label: AvianSuite Root API
  slug: aviansuite-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviansuite-com/openapi/aviansuite-com-root-api-openapi.yml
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
    content_signals: true
    llms_txt_url: https://aviansuite.com/llms.txt
    x-probed: https://aviansuite.com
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
name: AvianSuite
provenance_date: '2026-11-09'
provider_name: AvianSuite
provider_slug: aviansuite-com
slug: aviansuite-com-ai-preferences
source_date: '2026-11-09'
source_filename: aviansuite-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aviansuite.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AvianSuite\naid: aviansuite-com\nurl: https://aviansuite.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases\
  \ on the Services.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aviansuite.com/llms.txt\n  x-probed: https://aviansuite.com\n"
source_yaml_url: https://artifacts.apis.io/aviansuite-com/ai-preferences/aviansuite-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from AvianSuite's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Business Data
- Automation
- Platform
---
