---
api_specs:
- filename: lawdiver-com-openapi.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/lawdiver-com-openapi.yml
- filename: lawdiver-com-openapi-generated.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/_ae-authored/lawdiver-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: not attempt to disrupt, overload, scrape in violation of robots rules or rate limits we set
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
    llms_txt_url: https://lawdiver.com/llms.txt
    x-probed: https://lawdiver.com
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
name: LawDiver
provenance_date: '2026-11-09'
provider_name: LawDiver
provider_slug: lawdiver-com
slug: lawdiver-com-ai-preferences
source_date: '2026-11-09'
source_filename: lawdiver-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lawdiver.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LawDiver\naid: lawdiver-com\nurl: https://lawdiver.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: not attempt to disrupt, overload, scrape in violation of robots rules or rate limits we set\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lawdiver.com/llms.txt\n  x-probed: https://lawdiver.com\n"
source_yaml_url: https://artifacts.apis.io/lawdiver-com/ai-preferences/lawdiver-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LawDiver's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal Tech
- Legal Research
- Free
- Case Law
- Citations
- MCP
---
