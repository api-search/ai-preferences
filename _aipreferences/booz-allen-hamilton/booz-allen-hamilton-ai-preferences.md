---
api_specs:
- filename: booz-allen-hamilton-agile-api-openapi.yml
  format: yaml
  label: Booz Allen Hamilton Agile API
  slug: booz-allen-hamilton-agile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booz-allen-hamilton/openapi/booz-allen-hamilton-agile-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not deploy bots, use APIs, or otherwise use any method to scrape data or mine data from Booz Allen Information.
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
    llms_txt_url: https://www.boozallen.com/llms.txt
    x-probed: https://www.boozallen.com
  train_ai:
    stance: prohibited
    text: Booz Allen Information may not be used to train AI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Booz Allen Hamilton
provenance_date: '2026-11-09'
provider_name: Booz Allen Hamilton
provider_slug: booz-allen-hamilton
slug: booz-allen-hamilton-ai-preferences
source_date: '2026-11-09'
source_filename: booz-allen-hamilton-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.boozallen.com/tools/footer-navigation/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Booz Allen Hamilton\naid: booz-allen-hamilton\nurl: https://www.boozallen.com/tools/footer-navigation/terms-of-use.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Booz Allen Information may not be used to train AI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not deploy bots, use APIs, or otherwise use any method to scrape data or mine data from Booz Allen\n    Information.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.boozallen.com/llms.txt\n  x-probed: https://www.boozallen.com\n"
source_yaml_url: https://artifacts.apis.io/booz-allen-hamilton/ai-preferences/booz-allen-hamilton-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Booz Allen Hamilton's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Consulting
- Cybersecurity
- Defense
- Federal Government
- Intelligence
- Management Consulting
- Technology
- Fortune 500
---
