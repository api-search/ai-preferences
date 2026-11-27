---
api_specs:
- filename: bowmark-ai-library-api-openapi.yml
  format: yaml
  label: Bowmark AI Library API
  slug: bowmark-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bowmark-ai/openapi/bowmark-ai-library-api-openapi.yml
- filename: bowmark-ai-recipes-api-openapi.yml
  format: yaml
  label: Bowmark AI Recipes API
  slug: bowmark-ai-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bowmark-ai/openapi/bowmark-ai-recipes-api-openapi.yml
- filename: bowmark-ai-run-api-openapi.yml
  format: yaml
  label: Bowmark AI Run API
  slug: bowmark-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bowmark-ai/openapi/bowmark-ai-run-api-openapi.yml
- filename: bowmark-ai-scripts-api-openapi.yml
  format: yaml
  label: Bowmark AI Scripts API
  slug: bowmark-ai-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bowmark-ai/openapi/bowmark-ai-scripts-api-openapi.yml
- filename: bowmark-ai-sites-api-openapi.yml
  format: yaml
  label: Bowmark AI Sites API
  slug: bowmark-ai-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bowmark-ai/openapi/bowmark-ai-sites-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use the Service for botting or other abusive automation, including automated account creation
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
    llms_txt_url: https://bowmark.ai/llms.txt
    x-probed: https://bowmark.ai
  train_ai:
    stance: prohibited
    text: We do not use your Scripts, inputs, or results to train models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bowmark AI
provenance_date: '2026-11-09'
provider_name: Bowmark AI
provider_slug: bowmark-ai
slug: bowmark-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bowmark-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bowmark.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bowmark AI\naid: bowmark-ai\nurl: https://bowmark.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Scripts, inputs, or results to train models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use the Service for botting or other abusive automation, including automated account creation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://bowmark.ai/llms.txt\n  x-probed: https://bowmark.ai\n"
source_yaml_url: https://artifacts.apis.io/bowmark-ai/ai-preferences/bowmark-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bowmark AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Web
- Data Extraction
- Platform
- Company
---
