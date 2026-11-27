---
api_specs:
- filename: ebsco-content-api-openapi.yml
  format: yaml
  label: EBSCO Content API
  slug: ebsco-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebsco/openapi/ebsco-content-api-openapi.yml
- filename: ebsco-publishers-api-openapi.yml
  format: yaml
  label: EBSCO Publishers API
  slug: ebsco-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ebsco/openapi/ebsco-publishers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not to use (or attempt to use) any robot, spider or other automatic device, process or means to access the Website for any purpose, including monitoring or copying any of the material on the Website;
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
    llms_txt_url: null
    x-probed: https://www.ebsco.com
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
name: EBSCO
provenance_date: '2026-11-09'
provider_name: EBSCO
provider_slug: ebsco
slug: ebsco-ai-preferences
source_date: '2026-11-09'
source_filename: ebsco-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.ebsco.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EBSCO\naid: ebsco\nurl: https://legal.ebsco.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not to use (or attempt to use) any robot, spider or other automatic device, process or means to access the\n    Website for any purpose, including monitoring or copying any of the material on the Website;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ebsco.com\n"
source_yaml_url: https://artifacts.apis.io/ebsco/ai-preferences/ebsco-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EBSCO's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Research
- Library
- Education
- Information
---
