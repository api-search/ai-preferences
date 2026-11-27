---
api_specs:
- filename: autowhisper-xyz-openapi-generated.yml
  format: yaml
  label: AutoWhisper API
  slug: autowhisper-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autowhisper-xyz/openapi/_ae-authored/autowhisper-xyz-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools (e.g., crawlers, bots) to access or extract data from the Services, unless expressly authorized by us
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
    llms_txt_url: https://autowhisper.xyz/llms.txt
    x-probed: https://autowhisper.xyz
  train_ai:
    stance: conditional
    text: Use User Content to train and improve our AI models and machine learning systems
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AutoWhisper
provenance_date: '2026-11-09'
provider_name: AutoWhisper
provider_slug: autowhisper-xyz
slug: autowhisper-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: autowhisper-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://autowhisper.xyz/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AutoWhisper\naid: autowhisper-xyz\nurl: https://autowhisper.xyz/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use User Content to train and improve our AI models and machine learning systems\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools (e.g., crawlers, bots) to access or extract data from the Services, unless expressly\n    authorized by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://autowhisper.xyz/llms.txt\n  x-probed: https://autowhisper.xyz\n"
source_yaml_url: https://artifacts.apis.io/autowhisper-xyz/ai-preferences/autowhisper-xyz-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AutoWhisper's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- E-Commerce
- Content Generation
- Automation
---
