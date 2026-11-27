---
api_specs:
- filename: agentage-io-openapi-generated.yml
  format: yaml
  label: agentage-io API
  slug: agentage-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentage-io/openapi/_ae-authored/agentage-io-openapi-generated.yml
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
    llms_txt_url: https://agentage.io/llms.txt
    x-probed: https://agentage.io
  train_ai:
    stance: prohibited
    text: We claim no ownership of your data and do not use it to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: agentage-io
provenance_date: '2026-11-09'
provider_name: agentage-io
provider_slug: agentage-io
slug: agentage-io-ai-preferences
source_date: '2026-11-09'
source_filename: agentage-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentage.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agentage-io\naid: agentage-io\nurl: https://agentage.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We claim no ownership of your data and do not use it to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentage.io/llms.txt\n  x-probed: https://agentage.io\n"
source_yaml_url: https://artifacts.apis.io/agentage-io/ai-preferences/agentage-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from agentage-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Memory
- Collaboration
- Privacy
- EU-hosted
---
