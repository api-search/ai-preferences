---
api_specs:
- filename: runbios-openapi-generated.yml
  format: yaml
  label: UltraSafe AI API
  slug: runbios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbios/openapi/_ae-authored/runbios-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Probe, scan or disrupt the platform or the infrastructure it runs on, except through the documented APIs.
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
    llms_txt_url: https://runbios.ai/llms.txt
    x-probed: https://runbios.ai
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
name: UltraSafe AI
provenance_date: '2026-11-10'
provider_name: UltraSafe AI
provider_slug: runbios
slug: runbios-ai-preferences
source_date: '2026-11-10'
source_filename: runbios-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runbios.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UltraSafe AI\naid: runbios\nurl: https://runbios.ai/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Probe, scan or disrupt the platform or the infrastructure it runs on, except through the documented APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runbios.ai/llms.txt\n  x-probed:\
  \ https://runbios.ai\n"
source_yaml_url: https://artifacts.apis.io/runbios/ai-preferences/runbios-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from UltraSafe AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Enterprise
- Platform
- Training
- Inference
---
