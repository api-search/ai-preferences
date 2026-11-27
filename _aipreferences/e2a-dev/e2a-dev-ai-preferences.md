---
api_specs:
- filename: e2a-dev-api-openapi.yml
  format: yaml
  label: e2a API API
  slug: e2a-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2a-dev/openapi/_original/e2a-dev-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://e2a.dev/llms.txt
    x-probed: https://e2a.dev
  train_ai:
    stance: prohibited
    text: We do not sell your content and we do not train models on it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: e2a-dev
provenance_date: '2026-11-09'
provider_name: e2a-dev
provider_slug: e2a-dev
slug: e2a-dev-ai-preferences
source_date: '2026-11-09'
source_filename: e2a-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tokencanopy.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: e2a-dev\naid: e2a-dev\nurl: https://tokencanopy.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell your content and we do not train models on it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://e2a.dev/llms.txt\n  x-probed: https://e2a.dev\n"
source_yaml_url: https://artifacts.apis.io/e2a-dev/ai-preferences/e2a-dev-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from e2a-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email
- Open Source
- Artificial Intelligence
---
