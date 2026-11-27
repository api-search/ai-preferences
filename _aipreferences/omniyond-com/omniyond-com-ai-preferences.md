---
api_specs:
- filename: omniyond-com-mcp-api-openapi.yml
  format: yaml
  label: omniyond-com MCP API
  slug: omniyond-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omniyond-com/openapi/omniyond-com-mcp-api-openapi.yml
- filename: omniyond-com-scheduler-api-openapi.yml
  format: yaml
  label: omniyond-com Scheduler API
  slug: omniyond-com-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omniyond-com/openapi/omniyond-com-scheduler-api-openapi.yml
- filename: omniyond-com-utility-api-openapi.yml
  format: yaml
  label: omniyond-com Utility API
  slug: omniyond-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omniyond-com/openapi/omniyond-com-utility-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or data-mine our platform without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: You may also pay per call without an account using the x402 protocol (USDC on Base).
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://omniyond.com/llms.txt
    x-probed: https://omniyond.com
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
name: omniyond-com
provenance_date: '2026-11-10'
provider_name: omniyond-com
provider_slug: omniyond-com
slug: omniyond-com-ai-preferences
source_date: '2026-11-10'
source_filename: omniyond-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://omniyond.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: omniyond-com\naid: omniyond-com\nurl: https://omniyond.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or data-mine our platform without permission\nagent_purchases:\n  stance: allowed\n  text: You may also pay per call without an account using the x402 protocol (USDC on Base).\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://omniyond.com/llms.txt\n  x-probed: https://omniyond.com\n"
source_yaml_url: https://artifacts.apis.io/omniyond-com/ai-preferences/omniyond-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from omniyond-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Pay-per-use
- Scheduling
- Automation
---
