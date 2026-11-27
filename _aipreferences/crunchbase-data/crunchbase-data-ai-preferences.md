---
api_specs:
- filename: crunchbase-data-autocomplete-api-openapi.yml
  format: yaml
  label: Crunchbase Autocomplete API
  slug: crunchbase-data-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crunchbase-data/openapi/crunchbase-data-autocomplete-api-openapi.yml
- filename: crunchbase-data-deleted-entities-api-openapi.yml
  format: yaml
  label: Crunchbase Deleted Entities API
  slug: crunchbase-data-deleted-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crunchbase-data/openapi/crunchbase-data-deleted-entities-api-openapi.yml
- filename: crunchbase-data-entity-api-openapi.yml
  format: yaml
  label: Crunchbase Entity API
  slug: crunchbase-data-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crunchbase-data/openapi/crunchbase-data-entity-api-openapi.yml
- filename: crunchbase-data-metadata-api-openapi.yml
  format: yaml
  label: Crunchbase Metadata API
  slug: crunchbase-data-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crunchbase-data/openapi/crunchbase-data-metadata-api-openapi.yml
- filename: crunchbase-data-search-api-openapi.yml
  format: yaml
  label: Crunchbase Search API
  slug: crunchbase-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crunchbase-data/openapi/crunchbase-data-search-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Service or Content (through use of manual or automated means)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If you access or connect to the MCP Server through any third-party artificial intelligence platform, software, or application (each, an "AI Client"), you acknowledge and agree that your access is subject to the MCP Server Terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.crunchbase.com
  train_ai:
    stance: prohibited
    text: Uses or allows the Content to be used to train models (including generative artificial intelligence technologies); provided, however, that transient processing of Content by your AI Client strictly necessary to execute requests and generate Outputs via the MCP Server
  train_genai:
    stance: prohibited
    text: Uses or allows the Content to be used to train models (including generative artificial intelligence technologies)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crunchbase
provenance_date: '2026-11-09'
provider_name: Crunchbase
provider_slug: crunchbase-data
slug: crunchbase-data-ai-preferences
source_date: '2026-11-09'
source_filename: crunchbase-data-ai-preferences.yml
source_heading: AI Preferences
source_page: https://about.crunchbase.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crunchbase\naid: crunchbase-data\nurl: https://about.crunchbase.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Uses or allows the Content to be used to train models (including generative artificial intelligence technologies);\n    provided, however, that transient processing of Content by your AI Client strictly necessary to execute requests\n    and generate Outputs via the MCP Server\ntrain_genai:\n  stance: prohibited\n  text: Uses or allows the Content to be used to train models (including generative artificial intelligence technologies)\nai_use:\n  stance: conditional\n\
  \  text: If you access or connect to the MCP Server through any third-party artificial intelligence platform, software,\n    or application (each, an \"AI Client\"), you acknowledge and agree that your access is subject to the MCP Server\n    Terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Service or Content (through\n    use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crunchbase.com\n"
source_yaml_url: https://artifacts.apis.io/crunchbase-data/ai-preferences/crunchbase-data-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Crunchbase's own page on 2026-11-09.
synthetic: false
tags:
- Company Data
- Web Intelligence
- Funding Data
- Firmographics
- B2B Data
- investor-data
- Reference Data
- Private Markets
- Predictions
- Market Insights
- MCP
- Fortune 1000
- Startups
---
