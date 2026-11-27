---
api_specs:
- filename: sentineliq-net-agent-api-api-openapi.yml
  format: yaml
  label: sentineliq-net Agent API
  slug: sentineliq-net-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentineliq-net/openapi/sentineliq-net-agent-api-api-openapi.yml
- filename: sentineliq-net-mcp-api-openapi.yml
  format: yaml
  label: sentineliq-net MCP API
  slug: sentineliq-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentineliq-net/openapi/sentineliq-net-mcp-api-openapi.yml
- filename: sentineliq-net-property-research-api-openapi.yml
  format: yaml
  label: sentineliq-net Property Research API
  slug: sentineliq-net-property-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentineliq-net/openapi/sentineliq-net-property-research-api-openapi.yml
- filename: sentineliq-net-public-api-openapi.yml
  format: yaml
  label: sentineliq-net Public API
  slug: sentineliq-net-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentineliq-net/openapi/sentineliq-net-public-api-openapi.yml
- filename: sentineliq-net-seller-workflows-api-openapi.yml
  format: yaml
  label: sentineliq-net Seller Workflows API
  slug: sentineliq-net-seller-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentineliq-net/openapi/sentineliq-net-seller-workflows-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to reverse-engineer, scrape, or bulk-export SENTINEL’s responses.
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
    llms_txt_url: https://sentineliq.net/llms.txt
    x-probed: https://sentineliq.net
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
name: sentineliq-net
provenance_date: '2026-11-10'
provider_name: sentineliq-net
provider_slug: sentineliq-net
slug: sentineliq-net-ai-preferences
source_date: '2026-11-10'
source_filename: sentineliq-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sentineliq.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: sentineliq-net\naid: sentineliq-net\nurl: https://sentineliq.net/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to reverse-engineer, scrape, or bulk-export SENTINEL’s responses.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://sentineliq.net/llms.txt\n  x-probed: https://sentineliq.net\n"
source_yaml_url: https://artifacts.apis.io/sentineliq-net/ai-preferences/sentineliq-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from sentineliq-net's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Real Estate
- Data API
- Washington
- AI Integration
---
