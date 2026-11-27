---
api_specs:
- filename: caper-network-agent-api-openapi.yml
  format: yaml
  label: Caper Agent API
  slug: caper-network-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-agent-api-openapi.yml
- filename: caper-network-blog-api-openapi.yml
  format: yaml
  label: Caper Blog API
  slug: caper-network-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-blog-api-openapi.yml
- filename: caper-network-blog-xml-api-openapi.yml
  format: yaml
  label: Caper Blog.xml API
  slug: caper-network-blog-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-blog-xml-api-openapi.yml
- filename: caper-network-capers-api-openapi.yml
  format: yaml
  label: Caper Capers API
  slug: caper-network-capers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-capers-api-openapi.yml
- filename: caper-network-llms-txt-api-openapi.yml
  format: yaml
  label: Caper Llms.txt API
  slug: caper-network-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-llms-txt-api-openapi.yml
- filename: caper-network-mcp-api-openapi.yml
  format: yaml
  label: Caper MCP API
  slug: caper-network-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-mcp-api-openapi.yml
- filename: caper-network-sitemap-xml-api-openapi.yml
  format: yaml
  label: Caper Sitemap.xml API
  slug: caper-network-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-sitemap-xml-api-openapi.yml
- filename: caper-network-well-known-api-openapi.yml
  format: yaml
  label: Caper .well Known API
  slug: caper-network-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-well-known-api-openapi.yml
- filename: caper-network-wiki-api-openapi.yml
  format: yaml
  label: Caper Wiki API
  slug: caper-network-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caper-network/openapi/caper-network-wiki-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape it in a way that degrades it for others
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
    llms_txt_url: https://caper.network/llms.txt
    x-probed: https://caper.network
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
name: Caper
provenance_date: '2026-11-09'
provider_name: Caper
provider_slug: caper-network
slug: caper-network-ai-preferences
source_date: '2026-11-09'
source_filename: caper-network-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caper.network/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caper\naid: caper-network\nurl: https://caper.network/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape it in a way that degrades it for others\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://caper.network/llms.txt\n  x-probed: https://caper.network\n"
source_yaml_url: https://artifacts.apis.io/caper-network/ai-preferences/caper-network-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Caper's own page on 2026-11-09.
synthetic: false
tags:
- DAO
- Blockchain
- Fundraising
- Radix
- Decentralized
---
