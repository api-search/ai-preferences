---
api_specs:
- filename: avo-app-openapi-generated.yml
  format: yaml
  label: Avo API
  slug: avo-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avo-app/openapi/_ae-authored/avo-app-openapi-generated.yml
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
    llms_txt_url: https://www.avo.app/docs/llms.txt
    x-probed: https://www.avo.app
  train_ai:
    stance: conditional
    text: Avo may collect, analyze and use De-Identified Data and/or aggregate data to (a) analyze, improve, market or develop the products and services or new products and services; (b) train predictive models;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avo
provenance_date: '2026-11-09'
provider_name: Avo
provider_slug: avo-app
slug: avo-app-ai-preferences
source_date: '2026-11-09'
source_filename: avo-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avo.app/l/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avo\naid: avo-app\nurl: https://www.avo.app/l/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Avo may collect, analyze and use De-Identified Data and/or aggregate data to (a) analyze, improve, market\n    or develop the products and services or new products and services; (b) train predictive models;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.avo.app/docs/llms.txt\n  x-probed: https://www.avo.app\n"
source_yaml_url: https://artifacts.apis.io/avo-app/ai-preferences/avo-app-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Avo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Governance
- Analytics
- Artificial Intelligence
- Software-as-a-Service
---
