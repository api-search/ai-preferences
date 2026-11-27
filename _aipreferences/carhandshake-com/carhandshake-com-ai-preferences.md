---
api_specs:
- filename: carhandshake-com-openapi-generated.yml
  format: yaml
  label: Car Handshake API
  slug: carhandshake-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carhandshake-com/openapi/_ae-authored/carhandshake-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not interfere with the service, bypass rate limits, scrape at abusive volume
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Natural-language search and compatible AI services may interpret, rank, compare, or summarize returned listing information.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://carhandshake.com/llms.txt
    x-probed: https://carhandshake.com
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
name: Car Handshake
provenance_date: '2026-11-09'
provider_name: Car Handshake
provider_slug: carhandshake-com
slug: carhandshake-com-ai-preferences
source_date: '2026-11-09'
source_filename: carhandshake-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carhandshake.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Car Handshake\naid: carhandshake-com\nurl: https://carhandshake.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Natural-language search and compatible AI services may interpret, rank, compare, or summarize returned listing\n    information.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not interfere with the service, bypass rate limits, scrape at abusive volume\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://carhandshake.com/llms.txt\n  x-probed: https://carhandshake.com\n"
source_yaml_url: https://artifacts.apis.io/carhandshake-com/ai-preferences/carhandshake-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Car Handshake's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Car
- Marketplace
- Automotive
---
