---
api_specs:
- filename: spicrawl-com-batch-api-openapi.yml
  format: yaml
  label: spicrawl-com Batch API
  slug: spicrawl-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-batch-api-openapi.yml
- filename: spicrawl-com-browser-api-openapi.yml
  format: yaml
  label: spicrawl-com Browser API
  slug: spicrawl-com-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-browser-api-openapi.yml
- filename: spicrawl-com-fleet-api-openapi.yml
  format: yaml
  label: spicrawl-com Fleet API
  slug: spicrawl-com-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-fleet-api-openapi.yml
- filename: spicrawl-com-health-api-openapi.yml
  format: yaml
  label: spicrawl-com Health API
  slug: spicrawl-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-health-api-openapi.yml
- filename: spicrawl-com-requests-api-openapi.yml
  format: yaml
  label: spicrawl-com Requests API
  slug: spicrawl-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-requests-api-openapi.yml
- filename: spicrawl-com-scrape-api-openapi.yml
  format: yaml
  label: spicrawl-com Scrape API
  slug: spicrawl-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-scrape-api-openapi.yml
- filename: spicrawl-com-sessions-api-openapi.yml
  format: yaml
  label: spicrawl-com Sessions API
  slug: spicrawl-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-sessions-api-openapi.yml
- filename: spicrawl-com-usage-api-openapi.yml
  format: yaml
  label: spicrawl-com Usage API
  slug: spicrawl-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: you are responsible for requests made with your keys, including requests made by scripts, AI agents and MCP clients you have set up with them.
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
    llms_txt_url: https://spicrawl.com/llms.txt
    x-probed: https://spicrawl.com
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
name: spicrawl-com
provenance_date: '2026-11-10'
provider_name: spicrawl-com
provider_slug: spicrawl-com
slug: spicrawl-com-ai-preferences
source_date: '2026-11-10'
source_filename: spicrawl-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spicrawl.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: spicrawl-com\naid: spicrawl-com\nurl: https://spicrawl.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: you are responsible for requests made with your keys, including requests made by scripts, AI agents and\n    MCP clients you have set up with them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://spicrawl.com/llms.txt\n  x-probed: https://spicrawl.com\n"
source_yaml_url: https://artifacts.apis.io/spicrawl-com/ai-preferences/spicrawl-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from spicrawl-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Web Scraping
- Data Extraction
- Automation
- Artificial Intelligence
---
