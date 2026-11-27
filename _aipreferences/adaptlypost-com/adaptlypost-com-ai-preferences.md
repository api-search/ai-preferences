---
api_specs:
- filename: adaptlypost-com-api-openapi.json
  format: json
  label: AdaptlyPost Public API API
  slug: adaptlypost-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptlypost-com/openapi/_original/adaptlypost-com-api-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use bots or automated tools to access the Service without our okay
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
    llms_txt_url: https://adaptlypost.com/llms.txt
    x-probed: https://adaptlypost.com
  train_ai:
    stance: prohibited
    text: We don't use it to train or fine-tune AI models.
  train_genai:
    stance: prohibited
    text: We don't use it to train or fine-tune AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AdaptlyPost
provenance_date: '2026-11-09'
provider_name: AdaptlyPost
provider_slug: adaptlypost-com
slug: adaptlypost-com-ai-preferences
source_date: '2026-11-09'
source_filename: adaptlypost-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adaptlypost.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AdaptlyPost\naid: adaptlypost-com\nurl: https://adaptlypost.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use it to train or fine-tune AI models.\ntrain_genai:\n  stance: prohibited\n  text: We don't use it to train or fine-tune AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use bots or automated tools to access the Service without our okay\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://adaptlypost.com/llms.txt\n  x-probed: https://adaptlypost.com\n"
source_yaml_url: https://artifacts.apis.io/adaptlypost-com/ai-preferences/adaptlypost-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from AdaptlyPost's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Social Media
- Scheduling
- AI Agents
---
