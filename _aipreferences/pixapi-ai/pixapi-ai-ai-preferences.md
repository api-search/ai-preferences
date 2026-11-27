---
api_specs:
- filename: pixapi-ai-openapi-generated.yml
  format: yaml
  label: pixapi-ai API
  slug: pixapi-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixapi-ai/openapi/_ae-authored/pixapi-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, overload, reverse engineer, interfere with, or disrupt the Service except as expressly allowed by a written agreement.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including routing requests to upstream model providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://pixapi.ai/llms.txt
    x-probed: https://pixapi.ai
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
name: pixapi-ai
provenance_date: '2026-11-10'
provider_name: pixapi-ai
provider_slug: pixapi-ai
slug: pixapi-ai-ai-preferences
source_date: '2026-11-10'
source_filename: pixapi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pixapi.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pixapi-ai\naid: pixapi-ai\nurl: https://pixapi.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including routing requests to upstream model providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, overload, reverse engineer, interfere with, or disrupt the Service except as expressly allowed\n    by a written agreement.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://pixapi.ai/llms.txt\n  x-probed: https://pixapi.ai\n"
source_yaml_url: https://artifacts.apis.io/pixapi-ai/ai-preferences/pixapi-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from pixapi-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Machine Learning
---
