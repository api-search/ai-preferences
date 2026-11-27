---
api_specs:
- filename: supercompress-dev-openapi-generated.yml
  format: yaml
  label: supercompress-dev API
  slug: supercompress-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercompress-dev/openapi/_ae-authored/supercompress-dev-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for all activity under your account and keys, including usage by employees, contractors, agents, and automated systems you authorize.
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
    llms_txt_url: https://www.supercompress.dev/llms.txt
    x-probed: https://www.supercompress.dev
  train_ai:
    stance: conditional
    text: use the Services to develop a competing product by systematically extracting non-public model weights, proprietary datasets, or undisclosed algorithms from the hosted service (training on publicly documented APIs and your own outputs is not restricted by this bullet)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: supercompress-dev
provenance_date: '2026-11-10'
provider_name: supercompress-dev
provider_slug: supercompress-dev
slug: supercompress-dev-ai-preferences
source_date: '2026-11-10'
source_filename: supercompress-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.supercompress.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: supercompress-dev\naid: supercompress-dev\nurl: https://www.supercompress.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services to develop a competing product by systematically extracting non-public model weights, proprietary\n    datasets, or undisclosed algorithms from the hosted service (training on publicly documented APIs and your own\n    outputs is not restricted by this bullet)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: You are responsible for all activity under your account and keys, including usage by employees, contractors,\n    agents, and automated systems you authorize.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.supercompress.dev/llms.txt\n  x-probed: https://www.supercompress.dev\n"
source_yaml_url: https://artifacts.apis.io/supercompress-dev/ai-preferences/supercompress-dev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from supercompress-dev's own page on 2026-11-10.
synthetic: false
tags:
- LLM
- Compression
- Cost-Reduction
- Artificial Intelligence
- Developer Tools
---
