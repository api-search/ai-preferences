---
api_specs:
- filename: bisque-cloud-api-openapi.json
  format: json
  label: Bisque API API
  slug: bisque-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bisque-cloud/openapi/_original/bisque-cloud-api-openapi.json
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
    content_signals: true
    llms_txt_url: https://bisque.cloud/llms.txt
    x-probed: https://bisque.cloud
  train_ai:
    stance: prohibited
    text: We do not sell Your Content or use it to train AI models.
  train_genai:
    stance: prohibited
    text: We do not sell Your Content or use it to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bisque
provenance_date: '2026-11-09'
provider_name: Bisque
provider_slug: bisque-cloud
slug: bisque-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: bisque-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bisque.today/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bisque\naid: bisque-cloud\nurl: https://bisque.today/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell Your Content or use it to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not sell Your Content or use it to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bisque.cloud/llms.txt\n\
  \  x-probed: https://bisque.cloud\n"
source_yaml_url: https://artifacts.apis.io/bisque-cloud/ai-preferences/bisque-cloud-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Bisque's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Code Presentation
---
