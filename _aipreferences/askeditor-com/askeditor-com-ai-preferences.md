---
api_specs:
- filename: askeditor-com-estimate-api-openapi.yml
  format: yaml
  label: AskEditor Estimate API
  slug: askeditor-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-estimate-api-openapi.yml
- filename: askeditor-com-recipes-api-openapi.yml
  format: yaml
  label: AskEditor Recipes API
  slug: askeditor-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-recipes-api-openapi.yml
- filename: askeditor-com-run-api-openapi.yml
  format: yaml
  label: AskEditor Run API
  slug: askeditor-com-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-run-api-openapi.yml
- filename: askeditor-com-uploads-api-openapi.yml
  format: yaml
  label: AskEditor Uploads API
  slug: askeditor-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-uploads-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using automated means (bots, scrapers, crawlers) without permission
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
    llms_txt_url: https://askeditor.com/llms.txt
    x-probed: https://askeditor.com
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
name: AskEditor
provenance_date: '2026-11-09'
provider_name: AskEditor
provider_slug: askeditor-com
slug: askeditor-com-ai-preferences
source_date: '2026-11-09'
source_filename: askeditor-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askeditor.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AskEditor\naid: askeditor-com\nurl: https://askeditor.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using automated means (bots, scrapers, crawlers) without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://askeditor.com/llms.txt\n  x-probed: https://askeditor.com\n"
source_yaml_url: https://artifacts.apis.io/askeditor-com/ai-preferences/askeditor-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AskEditor's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video Editing
- Automation
- Productivity
---
