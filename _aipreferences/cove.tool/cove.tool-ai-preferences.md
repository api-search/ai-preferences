---
api_specs:
- filename: cove.tool-authentication-token-api-openapi.yml
  format: yaml
  label: Cove.Tool Authentication Token API
  slug: cove.tool-authentication-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-authentication-token-api-openapi.yml
- filename: cove.tool-daylight-analysis-api-openapi.yml
  format: yaml
  label: Cove.Tool Daylight Analysis API
  slug: cove.tool-daylight-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-daylight-analysis-api-openapi.yml
- filename: cove.tool-energy-codes-api-openapi.yml
  format: yaml
  label: Cove.Tool Energy Codes API
  slug: cove.tool-energy-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-energy-codes-api-openapi.yml
- filename: cove.tool-profiles-api-openapi.yml
  format: yaml
  label: Cove.Tool Profiles API
  slug: cove.tool-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-profiles-api-openapi.yml
- filename: cove.tool-project-geometry-api-openapi.yml
  format: yaml
  label: Cove.Tool Project Geometry API
  slug: cove.tool-project-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-project-geometry-api-openapi.yml
- filename: cove.tool-projects-api-openapi.yml
  format: yaml
  label: Cove.Tool Projects API
  slug: cove.tool-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-projects-api-openapi.yml
- filename: cove.tool-user-api-openapi.yml
  format: yaml
  label: Cove.Tool User API
  slug: cove.tool-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-user-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider or other automatic device, process or means to access the Software or Services for any purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer Data may be processed by cove’s AI systems only for the customer’s own project work
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cove.inc/llms.txt
    x-probed: https://cove.inc
  train_ai:
    stance: conditional
    text: cove will not use Customer Data, including project drawings, models, files, or any other intellectual property, to train, fine-tune, or develop its artificial intelligence (AI) systems without the customer’s explicit written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cove.Tool
provenance_date: '2026-11-09'
provider_name: Cove.Tool
provider_slug: cove.tool
slug: cove.tool-ai-preferences
source_date: '2026-11-09'
source_filename: cove.tool-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cove.inc/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cove.Tool\naid: cove.tool\nurl: https://cove.inc/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: cove will not use Customer Data, including project drawings, models, files, or any other intellectual property,\n    to train, fine-tune, or develop its artificial intelligence (AI) systems without the customer’s explicit written\n    consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer Data may be processed by cove’s AI systems only for the customer’s own project work\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: use any robot, spider or other automatic device, process or means to access the Software or Services for\n    any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cove.inc/llms.txt\n  x-probed: https://cove.inc\n"
source_yaml_url: https://artifacts.apis.io/cove.tool/ai-preferences/cove.tool-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Cove.Tool's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Building Performance
- Energy Modeling
- Daylight Analysis
- Sustainability
- Architecture
- AEC
- Simulation
- Embodied Carbon
- Building Design
---
