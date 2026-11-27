---
api_specs:
- filename: snapwonders-com-analyse-api-openapi.yml
  format: yaml
  label: snapwonders-com Analyse API
  slug: snapwonders-com-analyse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-analyse-api-openapi.yml
- filename: snapwonders-com-convert-api-openapi.yml
  format: yaml
  label: snapwonders-com Convert API
  slug: snapwonders-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-convert-api-openapi.yml
- filename: snapwonders-com-hide-api-openapi.yml
  format: yaml
  label: snapwonders-com Hide API
  slug: snapwonders-com-hide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-hide-api-openapi.yml
- filename: snapwonders-com-mcp-api-openapi.yml
  format: yaml
  label: snapwonders-com MCP API
  slug: snapwonders-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-mcp-api-openapi.yml
- filename: snapwonders-com-media-upload-direct-api-openapi.yml
  format: yaml
  label: snapwonders-com Media Upload - Direct API
  slug: snapwonders-com-media-upload-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-media-upload-direct-api-openapi.yml
- filename: snapwonders-com-media-upload-tus-resumable-api-openapi.yml
  format: yaml
  label: snapwonders-com Media Upload - TUS Resumable API
  slug: snapwonders-com-media-upload-tus-resumable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-media-upload-tus-resumable-api-openapi.yml
- filename: snapwonders-com-reveal-api-openapi.yml
  format: yaml
  label: snapwonders-com Reveal API
  slug: snapwonders-com-reveal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-reveal-api-openapi.yml
- filename: snapwonders-com-status-api-openapi.yml
  format: yaml
  label: snapwonders-com Status API
  slug: snapwonders-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapwonders-com/openapi/snapwonders-com-status-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use your account in any external tool / service, including but not limited to automation tools, scraping, data extraction tools, or by any means through a "bot".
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
    llms_txt_url: https://snapwonders.com/llms.txt
    x-probed: https://snapwonders.com
  train_ai:
    stance: prohibited
    text: The data is not used to train, enrich, or improve any machine learning model, AI system, or automated classifier without prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: snapwonders-com
provenance_date: '2026-11-10'
provider_name: snapwonders-com
provider_slug: snapwonders-com
slug: snapwonders-com-ai-preferences
source_date: '2026-11-10'
source_filename: snapwonders-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://snapwonders.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: snapwonders-com\naid: snapwonders-com\nurl: https://snapwonders.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: The data is not used to train, enrich, or improve any machine learning model, AI system, or automated classifier\n    without prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use your account in any external tool / service, including but not limited to automation\n    tools, scraping,\
  \ data extraction tools, or by any means through a \"bot\".\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://snapwonders.com/llms.txt\n  x-probed: https://snapwonders.com\n"
source_yaml_url: https://artifacts.apis.io/snapwonders-com/ai-preferences/snapwonders-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from snapwonders-com's own page on 2026-11-10.
synthetic: false
tags:
- Forensics
- Steganography
- Media Conversion
- Privacy
- Open Source
---
