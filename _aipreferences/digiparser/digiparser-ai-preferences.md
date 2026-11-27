---
api_specs:
- filename: digiparser-document-processing-api-openapi.yml
  format: yaml
  label: DigiParser Document processing API
  slug: digiparser-document-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digiparser/openapi/digiparser-document-processing-api-openapi.yml
- filename: digiparser-mcp-api-openapi.yml
  format: yaml
  label: DigiParser MCP API
  slug: digiparser-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digiparser/openapi/digiparser-mcp-api-openapi.yml
- filename: digiparser-parsers-api-openapi.yml
  format: yaml
  label: DigiParser Parsers API
  slug: digiparser-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digiparser/openapi/digiparser-parsers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To use automated systems (bots, scrapers) to access the Service without our express written permission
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
    llms_txt_url: https://www.digiparser.com/llms.txt
    x-probed: https://www.digiparser.com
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
name: DigiParser
provenance_date: '2026-11-09'
provider_name: DigiParser
provider_slug: digiparser
slug: digiparser-ai-preferences
source_date: '2026-11-09'
source_filename: digiparser-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.digiparser.com/docs/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DigiParser\naid: digiparser\nurl: https://www.digiparser.com/docs/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To use automated systems (bots, scrapers) to access the Service without our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.digiparser.com/llms.txt\n\
  \  x-probed: https://www.digiparser.com\n"
source_yaml_url: https://artifacts.apis.io/digiparser/ai-preferences/digiparser-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DigiParser's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Document Processing
- Automation
- Data Extraction
- Artificial Intelligence
---
