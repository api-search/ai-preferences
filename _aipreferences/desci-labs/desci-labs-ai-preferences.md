---
api_specs:
- filename: desci-labs-data-api-openapi.yml
  format: yaml
  label: DeSci Labs Data API
  slug: desci-labs-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desci-labs/openapi/desci-labs-data-api-openapi.yml
- filename: desci-labs-query-api-openapi.yml
  format: yaml
  label: DeSci Labs Query API
  slug: desci-labs-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desci-labs/openapi/desci-labs-query-api-openapi.yml
- filename: desci-labs-resolve-api-openapi.yml
  format: yaml
  label: DeSci Labs Resolve API
  slug: desci-labs-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desci-labs/openapi/desci-labs-resolve-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: spam, phish, pharm, pretext, spider, crawl, scrape or mine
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
    llms_txt_url: https://www.desci.com/llms.txt
    x-probed: https://www.desci.com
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
name: DeSci Labs
provenance_date: '2026-11-09'
provider_name: DeSci Labs
provider_slug: desci-labs
slug: desci-labs-ai-preferences
source_date: '2026-11-09'
source_filename: desci-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.desci.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeSci Labs\naid: desci-labs\nurl: https://www.desci.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: spam, phish, pharm, pretext, spider, crawl, scrape or mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.desci.com/llms.txt\n  x-probed: https://www.desci.com\n"
source_yaml_url: https://artifacts.apis.io/desci-labs/ai-preferences/desci-labs-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DeSci Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ai Enterprise Software
- Research Infrastructure
- Decentralized Science
- Scholarly Communication
- Persistent Identifiers
- Open Access
- AI Research Tools
- IPFS
- MCP
---
