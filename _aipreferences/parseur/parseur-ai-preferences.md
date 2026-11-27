---
api_specs:
- filename: parseur-async-api-openapi.yml
  format: yaml
  label: Parseur Async API
  slug: parseur-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-async-api-openapi.yml
- filename: parseur-bootstrap-api-openapi.yml
  format: yaml
  label: Parseur Bootstrap API
  slug: parseur-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-bootstrap-api-openapi.yml
- filename: parseur-document-api-openapi.yml
  format: yaml
  label: Parseur Document API
  slug: parseur-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-document-api-openapi.yml
- filename: parseur-parser-api-openapi.yml
  format: yaml
  label: Parseur Parser API
  slug: parseur-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-parser-api-openapi.yml
- filename: parseur-template-api-openapi.yml
  format: yaml
  label: Parseur Template API
  slug: parseur-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-template-api-openapi.yml
- filename: parseur-webhook-api-openapi.yml
  format: yaml
  label: Parseur Webhook API
  slug: parseur-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseur/openapi/parseur-webhook-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to collect user content or otherwise search or scrape the Services using automated means (such as harvesting bots, robots or scrapers) without our permission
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
    llms_txt_url: https://parseur.com/llms.txt
    x-probed: https://parseur.com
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
name: Parseur
provenance_date: '2026-11-10'
provider_name: Parseur
provider_slug: parseur
slug: parseur-ai-preferences
source_date: '2026-11-10'
source_filename: parseur-ai-preferences.yml
source_heading: AI Preferences
source_page: https://parseur.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Parseur\naid: parseur\nurl: https://parseur.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to collect user content or otherwise search or scrape the Services using automated means (such as harvesting\n    bots, robots or scrapers) without our permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://parseur.com/llms.txt\n  x-probed: https://parseur.com\n"
source_yaml_url: https://artifacts.apis.io/parseur/ai-preferences/parseur-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Parseur's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Document Parsing
- Document Processing
- Document Extraction
- Email Parsing
- OCR
- Data Extraction
- Vision AI
- Automation
- Webhook
- Mailboxes
- Software-as-a-Service
---
