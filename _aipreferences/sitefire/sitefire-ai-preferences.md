---
api_specs:
- filename: sitefire-book-demo-api-openapi.yml
  format: yaml
  label: Sitefire Book Demo API
  slug: sitefire-book-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitefire/openapi/sitefire-book-demo-api-openapi.yml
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
    content_signals: true
    llms_txt_url: https://sitefire.ai/llms.txt
    x-probed: https://sitefire.ai
  train_ai:
    stance: conditional
    text: The Customer may opt out of the use of its Aggregated Statistics for improving AI models at any time by email to privacy@sitefire.ai .
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sitefire
provenance_date: '2026-11-10'
provider_name: Sitefire
provider_slug: sitefire
slug: sitefire-ai-preferences
source_date: '2026-11-10'
source_filename: sitefire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sitefire.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sitefire\naid: sitefire\nurl: https://sitefire.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Customer may opt out of the use of its Aggregated Statistics for improving AI models at any time by\n    email to privacy@sitefire.ai .\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://sitefire.ai/llms.txt\n\
  \  x-probed: https://sitefire.ai\n"
source_yaml_url: https://artifacts.apis.io/sitefire/ai-preferences/sitefire-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Sitefire's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Generative Engine Optimization
- AI Visibility
- Marketing
- SEO
- Analytics
- Artificial Intelligence
- Content Generation
- MCP
- Agents
---
