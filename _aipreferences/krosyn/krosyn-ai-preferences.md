---
api_specs:
- filename: krosyn-connectors-api-openapi.yml
  format: yaml
  label: Chmura Software Connectors API
  slug: krosyn-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krosyn/openapi/krosyn-connectors-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to scrape, crawl, or extract data from the Service outside of the intended API functionality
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
    llms_txt_url: https://krosyn.com/llms.txt
    x-probed: https://krosyn.com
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
name: Chmura Software
provenance_date: '2026-11-09'
provider_name: Chmura Software
provider_slug: krosyn
slug: krosyn-ai-preferences
source_date: '2026-11-09'
source_filename: krosyn-ai-preferences.yml
source_heading: AI Preferences
source_page: https://krosyn.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chmura Software\naid: krosyn\nurl: https://krosyn.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to scrape, crawl, or extract data from the Service outside of the intended API functionality\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://krosyn.com/llms.txt\n\
  \  x-probed: https://krosyn.com\n"
source_yaml_url: https://artifacts.apis.io/krosyn/ai-preferences/krosyn-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chmura Software's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Developer Tools
- Security
---
