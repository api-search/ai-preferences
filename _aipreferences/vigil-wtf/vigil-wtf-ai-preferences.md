---
api_specs:
- filename: vigil-wtf-vigil-proxy-api-openapi.yml
  format: yaml
  label: Vigil Proxy
  slug: vigil-wtf-vigil-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigil-wtf/openapi/vigil-wtf-vigil-proxy-api-openapi.yml
- filename: vigil-wtf-feedback-api-openapi.yml
  format: yaml
  label: Vigil Feedback API
  slug: vigil-wtf-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigil-wtf/openapi/vigil-wtf-feedback-api-openapi.yml
claim_count: 2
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
    llms_txt_url: https://www.vigil.tools/llms.txt
    x-probed: https://www.vigil.wtf
  train_ai:
    stance: prohibited
    text: we do not use your prompts, responses or telemetry to train any model.
  train_genai:
    stance: prohibited
    text: we do not use your prompts, responses or telemetry to train any model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vigil
provenance_date: '2026-11-10'
provider_name: Vigil
provider_slug: vigil-wtf
slug: vigil-wtf-ai-preferences
source_date: '2026-11-10'
source_filename: vigil-wtf-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vigil.tools/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vigil\naid: vigil-wtf\nurl: https://www.vigil.tools/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use your prompts, responses or telemetry to train any model.\ntrain_genai:\n  stance: prohibited\n  text: we do not use your prompts, responses or telemetry to train any model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.vigil.tools/llms.txt\n\
  \  x-probed: https://www.vigil.wtf\n"
source_yaml_url: https://artifacts.apis.io/vigil-wtf/ai-preferences/vigil-wtf-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Vigil's own page on 2026-11-10.
synthetic: false
tags:
- Monitoring
- AI Middleware
- Security
- Analytics
---
