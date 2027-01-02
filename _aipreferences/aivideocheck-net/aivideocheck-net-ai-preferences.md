---
api_specs:
- filename: aivideocheck-net-account-api-openapi.yml
  format: yaml
  label: AI Video Check Account API
  slug: aivideocheck-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-account-api-openapi.yml
- filename: aivideocheck-net-checks-api-openapi.yml
  format: yaml
  label: AI Video Check Checks API
  slug: aivideocheck-net-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-checks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping the website, submitting checks through the website by automated means, attacks on the Service (such as denial of service)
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
    llms_txt_url: null
    x-probed: https://aivideocheck.net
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
name: AI Video Check
provenance_date: '2026-11-09'
provider_name: AI Video Check
provider_slug: aivideocheck-net
slug: aivideocheck-net-ai-preferences
source_date: '2026-11-09'
source_filename: aivideocheck-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aivideocheck.net/en/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI Video Check\naid: aivideocheck-net\nurl: https://www.aivideocheck.net/en/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping the website, submitting checks through the website by automated means, attacks on the Service (such\n    as denial of service)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://aivideocheck.net\n"
source_yaml_url: https://artifacts.apis.io/aivideocheck-net/ai-preferences/aivideocheck-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AI Video Check's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video
- Detection
- Ukrainian
- Services
---
