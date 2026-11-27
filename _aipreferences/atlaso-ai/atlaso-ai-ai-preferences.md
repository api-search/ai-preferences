---
api_specs:
- filename: atlaso-ai-openapi-generated.yml
  format: yaml
  label: Atlaso Labs Inc. API
  slug: atlaso-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlaso-ai/openapi/_ae-authored/atlaso-ai-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to abuse, scrape, reverse-engineer, or attempt to extract the underlying Atlaso engine, models, or other intellectual property
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Service sends selected stored Memory text to our AI sub-processor, Fireworks AI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.atlaso.ai/llms.txt
    x-probed: https://atlaso.ai
  train_ai:
    stance: prohibited
    text: We do not operate a training endpoint and we do not train Atlaso models on your Memory.
  train_genai:
    stance: prohibited
    text: No model is trained on your Memories.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atlaso Labs Inc.
provenance_date: '2026-11-09'
provider_name: Atlaso Labs Inc.
provider_slug: atlaso-ai
slug: atlaso-ai-ai-preferences
source_date: '2026-11-09'
source_filename: atlaso-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atlaso.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atlaso Labs Inc.\naid: atlaso-ai\nurl: https://www.atlaso.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not operate a training endpoint and we do not train Atlaso models on your Memory.\ntrain_genai:\n  stance: prohibited\n  text: No model is trained on your Memories.\nai_use:\n  stance: allowed\n  text: the Service sends selected stored Memory text to our AI sub-processor, Fireworks AI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to abuse, scrape, reverse-engineer, or attempt to extract the underlying Atlaso engine,\
  \ models, or other\n    intellectual property\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.atlaso.ai/llms.txt\n  x-probed: https://atlaso.ai\n"
source_yaml_url: https://artifacts.apis.io/atlaso-ai/ai-preferences/atlaso-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Atlaso Labs Inc.'s own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- Integration
- Platform
- Tools
---
