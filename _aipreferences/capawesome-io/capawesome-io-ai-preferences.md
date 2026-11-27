---
api_specs:
- filename: capawesome-io-app-build-shares-api-openapi.yml
  format: yaml
  label: capawesome-io App Build Shares API
  slug: capawesome-io-app-build-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capawesome-io/openapi/capawesome-io-app-build-shares-api-openapi.yml
- filename: capawesome-io-apps-api-openapi.yml
  format: yaml
  label: capawesome-io Apps API
  slug: capawesome-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capawesome-io/openapi/capawesome-io-apps-api-openapi.yml
- filename: capawesome-io-jobs-api-openapi.yml
  format: yaml
  label: capawesome-io Jobs API
  slug: capawesome-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capawesome-io/openapi/capawesome-io-jobs-api-openapi.yml
claim_count: 3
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
    stance: conditional
    text: Use of such features is opt-in per request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://capawesome.io/docs/llms.txt
    x-probed: https://capawesome.io
  train_ai:
    stance: prohibited
    text: The Provider shall not use customer data (including source code, build artefacts, credentials, and end-user SDK data) for training, fine-tuning, or improving AI or ML models.
  train_genai:
    stance: prohibited
    text: The Provider shall not use customer data (including source code, build artefacts, credentials, and end-user SDK data) for training, fine-tuning, or improving AI or ML models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: capawesome-io
provenance_date: '2026-11-09'
provider_name: capawesome-io
provider_slug: capawesome-io
slug: capawesome-io-ai-preferences
source_date: '2026-11-09'
source_filename: capawesome-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://capawesome.io/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: capawesome-io\naid: capawesome-io\nurl: https://capawesome.io/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: The Provider shall not use customer data (including source code, build artefacts, credentials, and end-user\n    SDK data) for training, fine-tuning, or improving AI or ML models.\ntrain_genai:\n  stance: prohibited\n  text: The Provider shall not use customer data (including source code, build artefacts, credentials, and end-user\n    SDK data) for training, fine-tuning, or improving AI or ML models.\nai_use:\n  stance: conditional\n  text: Use of such\
  \ features is opt-in per request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://capawesome.io/docs/llms.txt\n  x-probed: https://capawesome.io\n"
source_yaml_url: https://artifacts.apis.io/capawesome-io/ai-preferences/capawesome-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from capawesome-io's own page on 2026-11-09.
synthetic: false
tags:
- Mobile
- DevOps
- CI/CD
- OTA
- Capacitor
- Ionic
---
