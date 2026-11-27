---
api_specs:
- filename: choozle-authorization-api-openapi.yml
  format: yaml
  label: Choozle Authorization API
  slug: choozle-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choozle/openapi/choozle-authorization-api-openapi.yml
- filename: choozle-reporting-api-openapi.yml
  format: yaml
  label: Choozle Reporting API
  slug: choozle-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choozle/openapi/choozle-reporting-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (a) copying, distributing, or disclosing any part of the Choozle Site or Services in any medium, including without limitation by any automated or non-automated ‘scraping’;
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
    llms_txt_url: https://choozle.com/llms.txt
    x-probed: https://choozle.com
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
name: Choozle
provenance_date: '2026-11-09'
provider_name: Choozle
provider_slug: choozle
slug: choozle-ai-preferences
source_date: '2026-11-09'
source_filename: choozle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://choozle.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Choozle\naid: choozle\nurl: https://choozle.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (a) copying, distributing, or disclosing any part of the Choozle Site or Services in any medium, including\n    without limitation by any automated or non-automated ‘scraping’;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://choozle.com/llms.txt\n  x-probed: https://choozle.com\n"
source_yaml_url: https://artifacts.apis.io/choozle/ai-preferences/choozle-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Choozle's own page on 2026-11-09.
synthetic: false
tags:
- Digital Advertising
- Programmatic Advertising
- DSP
- Advertising Reporting
- Campaign Reporting
- Display Advertising
- Connected TV
- CTV
- Video Advertising
- Native Advertising
- Digital Out Of Home
- Reporting
- Real-Time Bidding
- RTB
- AdTech
---
