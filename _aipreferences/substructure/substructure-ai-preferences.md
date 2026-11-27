---
api_specs:
- filename: substructure-openapi-generated.yml
  format: yaml
  label: Substructure API
  slug: substructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substructure/openapi/_ae-authored/substructure-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent acting on your instructions is you.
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
    llms_txt_url: https://substructure.ai/llms.txt
    x-probed: https://substructure.ai
  train_ai:
    stance: prohibited
    text: We do not use your content to train models, and we do not sell it.
  train_genai:
    stance: prohibited
    text: We do not use your content to train models, and we do not sell it.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Substructure
provenance_date: '2026-11-10'
provider_name: Substructure
provider_slug: substructure
slug: substructure-ai-preferences
source_date: '2026-11-10'
source_filename: substructure-ai-preferences.yml
source_heading: AI Preferences
source_page: https://substructure.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Substructure\naid: substructure\nurl: https://substructure.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train models, and we do not sell it.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train models, and we do not sell it.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An agent acting on your instructions is you.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://substructure.ai/llms.txt\n  x-probed: https://substructure.ai\n"
source_yaml_url: https://artifacts.apis.io/substructure/ai-preferences/substructure-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Substructure's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Cloud-Native
- Automation
---
