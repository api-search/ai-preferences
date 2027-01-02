---
api_specs:
- filename: akoya-openapi-generated.yml
  format: yaml
  label: Akoya API
  slug: akoya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akoya/openapi/_ae-authored/akoya-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system, including “robots,” “spiders,” or “offline readers,” to access the DAN or the Site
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
    llms_txt_url: null
    x-probed: https://akoya.com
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
name: Akoya
provenance_date: '2026-11-09'
provider_name: Akoya
provider_slug: akoya
slug: akoya-ai-preferences
source_date: '2026-11-09'
source_filename: akoya-ai-preferences.yml
source_heading: AI Preferences
source_page: https://akoya.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Akoya\naid: akoya\nurl: https://akoya.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system, including “robots,” “spiders,” or “offline readers,” to access the DAN\n    or the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://akoya.com\n"
source_yaml_url: https://artifacts.apis.io/akoya/ai-preferences/akoya-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Akoya's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Open Banking
- Open Finance
- Aggregator
- Data Access Network
- Tokenized
- Consumer-Permissioned
- FDX
- Account Aggregation
- United States
- Data Aggregation
---
