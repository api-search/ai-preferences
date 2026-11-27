---
api_specs:
- filename: avian-openapi-generated.yml
  format: yaml
  label: Avian.io API
  slug: avian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avian/openapi/_ae-authored/avian-openapi-generated.yml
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
    llms_txt_url: https://avian.io/llms.txt
    x-probed: https://avian.io
  train_ai:
    stance: prohibited
    text: We do not use your Input or Output to train, fine-tune, or improve any AI models.
  train_genai:
    stance: prohibited
    text: We do not use your Input or Output to train, fine-tune, or improve any AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avian.io
provenance_date: '2026-11-09'
provider_name: Avian.io
provider_slug: avian
slug: avian-ai-preferences
source_date: '2026-11-09'
source_filename: avian-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avian.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avian.io\naid: avian\nurl: https://avian.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Input or Output to train, fine-tune, or improve any AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Input or Output to train, fine-tune, or improve any AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://avian.io/llms.txt\n  x-probed: https://avian.io\n"
source_yaml_url: https://artifacts.apis.io/avian/ai-preferences/avian-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Avian.io's own page on 2026-11-09.
synthetic: false
tags:
- Inference
- Compute
- OpenAI Compatibility
- GPU Compute
- Enterprise Security
---
