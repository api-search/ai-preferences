---
api_specs:
- filename: relaygpu-com-openapi-generated.yml
  format: yaml
  label: relaygpu-com API
  slug: relaygpu-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaygpu-com/openapi/_ae-authored/relaygpu-com-openapi-generated.yml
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
    llms_txt_url: https://relaygpu.com/llms.txt
    x-probed: https://relaygpu.com
  train_ai:
    stance: prohibited
    text: Relay does not sell Customer Content and does not use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: relaygpu-com
provenance_date: '2026-11-10'
provider_name: relaygpu-com
provider_slug: relaygpu-com
slug: relaygpu-com-ai-preferences
source_date: '2026-11-10'
source_filename: relaygpu-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://relaygpu.com/legals/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: relaygpu-com\naid: relaygpu-com\nurl: https://relaygpu.com/legals/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Relay does not sell Customer Content and does not use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://relaygpu.com/llms.txt\n  x-probed: https://relaygpu.com\n"
source_yaml_url: https://artifacts.apis.io/relaygpu-com/ai-preferences/relaygpu-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from relaygpu-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Compute
- GPU
- Cloud
---
