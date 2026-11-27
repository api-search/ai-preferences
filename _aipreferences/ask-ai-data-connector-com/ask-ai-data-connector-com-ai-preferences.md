---
api_specs:
- filename: ask-ai-data-connector-com-gpt-api-openapi.yml
  format: yaml
  label: Ask AI Gpt API
  slug: ask-ai-data-connector-com-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ask-ai-data-connector-com/openapi/ask-ai-data-connector-com-gpt-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or otherwise extract data from the Service outside of the provided API
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We provide API keys that allow authorised AI tools to query your synced data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ask-ai-data-connector.com/llms.txt
    x-probed: https://ask-ai-data-connector.com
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
name: Ask AI
provenance_date: '2026-11-09'
provider_name: Ask AI
provider_slug: ask-ai-data-connector-com
slug: ask-ai-data-connector-com-ai-preferences
source_date: '2026-11-09'
source_filename: ask-ai-data-connector-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ask-ai-data-connector.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ask AI\naid: ask-ai-data-connector-com\nurl: https://ask-ai-data-connector.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We provide API keys that allow authorised AI tools to query your synced data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or otherwise extract data from the Service outside of the provided API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://ask-ai-data-connector.com/llms.txt\n  x-probed: https://ask-ai-data-connector.com\n"
source_yaml_url: https://artifacts.apis.io/ask-ai-data-connector-com/ai-preferences/ask-ai-data-connector-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Ask AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- E-Commerce
- Shopify
- No-Code
---
