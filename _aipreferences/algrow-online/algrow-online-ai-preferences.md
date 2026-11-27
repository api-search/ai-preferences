---
api_specs:
- filename: algrow-online-openapi-generated.yml
  format: yaml
  label: Algrow API
  slug: algrow-online-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algrow-online/openapi/_ae-authored/algrow-online-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts, bots, browser extensions, headless browsers, API calls, or any other non-manual means to interact with the Site or its Services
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
    llms_txt_url: https://algrow.online/llms.txt
    x-probed: https://algrow.online
  train_ai:
    stance: prohibited
    text: to use the Data to build, train, seed, or improve any product, dataset, model or service.
  train_genai:
    stance: prohibited
    text: to use the Data to build, train, seed, or improve any product, dataset, model or service.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Algrow
provenance_date: '2026-11-09'
provider_name: Algrow
provider_slug: algrow-online
slug: algrow-online-ai-preferences
source_date: '2026-11-09'
source_filename: algrow-online-ai-preferences.yml
source_heading: AI Preferences
source_page: https://algrow.online/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Algrow\naid: algrow-online\nurl: https://algrow.online/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to use the Data to build, train, seed, or improve any product, dataset, model or service.\ntrain_genai:\n  stance: prohibited\n  text: to use the Data to build, train, seed, or improve any product, dataset, model or service.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts, bots, browser extensions, headless browsers, API calls, or any other non-manual means\n    to\
  \ interact with the Site or its Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://algrow.online/llms.txt\n  x-probed: https://algrow.online\n"
source_yaml_url: https://artifacts.apis.io/algrow-online/ai-preferences/algrow-online-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Algrow's own page on 2026-11-09.
synthetic: false
tags:
- YouTube
- Content Creation
- Artificial Intelligence
- Analytics
- Marketing
---
