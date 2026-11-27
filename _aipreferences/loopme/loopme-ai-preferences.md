---
api_specs:
- filename: loopme-ad-serving-api-openapi.yml
  format: yaml
  label: LoopMe S2S Ad Serving API
  slug: loopme-ad-serving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-ad-serving-api-openapi.yml
- filename: loopme-advertiser-reporting-api-openapi.yml
  format: yaml
  label: LoopMe Advertiser Reporting API
  slug: loopme-advertiser-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-advertiser-reporting-api-openapi.yml
- filename: loopme-publisher-reporting-api-openapi.yml
  format: yaml
  label: LoopMe Publisher Reporting API
  slug: loopme-publisher-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopme/openapi/loopme-publisher-reporting-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access the Site for any purpose without our express written permission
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://loopme.cool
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
name: LoopMe
provenance_date: '2026-11-09'
provider_name: LoopMe
provider_slug: loopme
slug: loopme-ai-preferences
source_date: '2026-11-09'
source_filename: loopme-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.loopme.com/legal-centre/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LoopMe\naid: loopme\nurl: https://legal.loopme.com/legal-centre/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access the Site for any purpose without our express\n    written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://loopme.cool\n"
source_yaml_url: https://artifacts.apis.io/loopme/ai-preferences/loopme-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LoopMe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- AdTech
- Mobile Advertising
- CTV
- Reporting
- Programmatic
- Ai Enterprise Software
- SDK
---
