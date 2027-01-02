---
api_specs:
- filename: tinyfish-automation-api-openapi.yml
  format: yaml
  label: TinyFish Automation API
  slug: tinyfish-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-automation-api-openapi.yml
- filename: tinyfish-runs-api-openapi.yml
  format: yaml
  label: TinyFish Runs API
  slug: tinyfish-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-runs-api-openapi.yml
- filename: tinyfish-tinyfish-browser-api-api-openapi.yml
  format: yaml
  label: TinyFish Browser API
  slug: tinyfish-tinyfish-browser-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-browser-api-api-openapi.yml
- filename: tinyfish-tinyfish-search-api-api-openapi.yml
  format: yaml
  label: TinyFish Search API
  slug: tinyfish-tinyfish-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-search-api-api-openapi.yml
- filename: tinyfish-usage-api-openapi.yml
  format: yaml
  label: TinyFish Usage API
  slug: tinyfish-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-usage-api-openapi.yml
- filename: tinyfish-vault-api-openapi.yml
  format: yaml
  label: TinyFish Vault API
  slug: tinyfish-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-vault-api-openapi.yml
- filename: tinyfish-fetch-api-openapi.yml
  format: yaml
  label: TinyFish Fetch API
  slug: tinyfish-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-fetch-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) scrape, index, or compile Site Content, or use any automated means to access the Services other than through the programmatic interfaces Tiny Fish provides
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
    llms_txt_url: https://www.tinyfish.ai/llms.txt
    x-probed: https://www.tinyfish.ai
  train_ai:
    stance: conditional
    text: train, fine-tune, evaluate, and improve Tiny Fish's artificial intelligence and machine learning models, subject to commercially reasonable safeguards designed to prevent the disclosure of your confidential information to other customers
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TinyFish
provenance_date: '2026-11-10'
provider_name: TinyFish
provider_slug: tinyfish
slug: tinyfish-ai-preferences
source_date: '2026-11-10'
source_filename: tinyfish-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tinyfish.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TinyFish\naid: tinyfish\nurl: https://www.tinyfish.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: train, fine-tune, evaluate, and improve Tiny Fish's artificial intelligence and machine learning models,\n    subject to commercially reasonable safeguards designed to prevent the disclosure of your confidential information\n    to other customers\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) scrape, index, or compile Site Content,\
  \ or use any automated means to access the Services other than\n    through the programmatic interfaces Tiny Fish provides\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tinyfish.ai/llms.txt\n  x-probed: https://www.tinyfish.ai\n"
source_yaml_url: https://artifacts.apis.io/tinyfish/ai-preferences/tinyfish-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from TinyFish's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Browser Automation
- Web Scraping
- Search
- MCP
- Data Extraction
---
