---
api_specs:
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp Ask API
  slug: citestamp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp reference-check API
  slug: citestamp-com-check
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Free keys and Pro tokens are for your own research and the tools you use yourself, AI agents included.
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
    llms_txt_url: https://citestamp.com/llms.txt
    x-probed: https://citestamp.com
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
name: CiteStamp
provenance_date: '2026-11-09'
provider_name: CiteStamp
provider_slug: citestamp-com
slug: citestamp-com-ai-preferences
source_date: '2026-11-09'
source_filename: citestamp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citestamp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CiteStamp\naid: citestamp-com\nurl: https://citestamp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Free keys and Pro tokens are for your own research and the tools you use yourself, AI agents included.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://citestamp.com/llms.txt\n  x-probed:\
  \ https://citestamp.com\n"
source_yaml_url: https://artifacts.apis.io/citestamp-com/ai-preferences/citestamp-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CiteStamp's own page on 2026-11-09.
synthetic: false
tags:
- Citation Graph
- Scholarly Metadata
- Bibliography Checking
- AI Integration
- Publishers
- Research Integrity
- DOI
- Open Data
- MCP
---
