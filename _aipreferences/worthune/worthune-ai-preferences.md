---
api_specs:
- filename: worthune-openapi-generated.yml
  format: yaml
  label: Worthune API
  slug: worthune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/_ae-authored/worthune-openapi-generated.yml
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
    llms_txt_url: https://worthune.com/llms.txt
    x-probed: https://worthune.com
  train_ai:
    stance: prohibited
    text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published Specs and Eval Datasets.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Worthune
provenance_date: '2026-11-10'
provider_name: Worthune
provider_slug: worthune
slug: worthune-ai-preferences
source_date: '2026-11-10'
source_filename: worthune-ai-preferences.yml
source_heading: AI Preferences
source_page: https://worthune.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Worthune\naid: worthune\nurl: https://worthune.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published\n    Specs and Eval Datasets.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://worthune.com/llms.txt\n\
  \  x-probed: https://worthune.com\n"
source_yaml_url: https://artifacts.apis.io/worthune/ai-preferences/worthune-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Worthune's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- WealthTech
- Platform
---
