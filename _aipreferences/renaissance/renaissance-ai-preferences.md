---
api_specs:
- filename: renaissance-lexile-api-openapi.yml
  format: yaml
  label: Lexile API
  slug: lexile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-lexile-api-openapi.yml
- filename: renaissance-classes-api-openapi.yml
  format: yaml
  label: Renaissance Classes API
  slug: renaissance-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-classes-api-openapi.yml
- filename: renaissance-events-api-openapi.yml
  format: yaml
  label: Renaissance Events API
  slug: renaissance-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-events-api-openapi.yml
- filename: renaissance-health-api-openapi.yml
  format: yaml
  label: Renaissance Health API
  slug: renaissance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-health-api-openapi.yml
- filename: renaissance-pathway-api-openapi.yml
  format: yaml
  label: Renaissance Pathway API
  slug: renaissance-pathway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-pathway-api-openapi.yml
- filename: renaissance-predictions-api-openapi.yml
  format: yaml
  label: Renaissance Predictions API
  slug: renaissance-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-predictions-api-openapi.yml
- filename: renaissance-reading-level-api-openapi.yml
  format: yaml
  label: Renaissance Reading Level API
  slug: renaissance-reading-level-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-reading-level-api-openapi.yml
- filename: renaissance-skills-api-openapi.yml
  format: yaml
  label: Renaissance Skills API
  slug: renaissance-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-skills-api-openapi.yml
- filename: renaissance-utility-api-openapi.yml
  format: yaml
  label: Renaissance Utility API
  slug: renaissance-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renaissance/openapi/renaissance-utility-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Website for any purpose, including monitoring or copying any of the material on the Website.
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
    llms_txt_url: https://www.renaissance.com/llms.txt
    x-probed: https://www.renaissance.com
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
name: Renaissance
provenance_date: '2026-11-10'
provider_name: Renaissance
provider_slug: renaissance
slug: renaissance-ai-preferences
source_date: '2026-11-10'
source_filename: renaissance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.renaissance.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Renaissance\naid: renaissance\nurl: https://www.renaissance.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the Website for any purpose,\n    including monitoring or copying any of the material on the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.renaissance.com/llms.txt\n  x-probed: https://www.renaissance.com\n"
source_yaml_url: https://artifacts.apis.io/renaissance/ai-preferences/renaissance-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Renaissance's own page on 2026-11-10.
synthetic: false
tags:
- Education
- EdTech
- K-12
- Assessment
- Learning Analytics
- Student Data
- OneRoster
- LTI
- Ed-Fi
- Rostering
- Interoperability
- Machine Learning
---
