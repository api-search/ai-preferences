---
api_specs:
- filename: underlayerhq-com-openapi-generated.yml
  format: yaml
  label: underlayerhq-com API
  slug: underlayerhq-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/underlayerhq-com/openapi/_ae-authored/underlayerhq-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI assistants connected through our MCP server cannot publish a course.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Generated Content is produced by AI models and can be inaccurate, incomplete, or unsuitable for a given context
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://underlayerhq.com/llms.txt
    x-probed: https://underlayerhq.com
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
name: underlayerhq-com
provenance_date: '2026-11-10'
provider_name: underlayerhq-com
provider_slug: underlayerhq-com
slug: underlayerhq-com-ai-preferences
source_date: '2026-11-10'
source_filename: underlayerhq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://underlayerhq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: underlayerhq-com\naid: underlayerhq-com\nurl: https://underlayerhq.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Generated Content is produced by AI models and can be inaccurate, incomplete, or unsuitable for a given\n    context\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: AI assistants connected through our MCP server cannot publish a course.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://underlayerhq.com/llms.txt\n  x-probed: https://underlayerhq.com\n"
source_yaml_url: https://artifacts.apis.io/underlayerhq-com/ai-preferences/underlayerhq-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from underlayerhq-com's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Software-as-a-Service
- Training
- LMS
- Embeddings
---
