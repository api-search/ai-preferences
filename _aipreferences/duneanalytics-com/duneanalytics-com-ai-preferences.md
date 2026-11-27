---
api_specs:
- filename: duneanalytics-com-openapi-generated.yml
  format: yaml
  label: Dune Analytics API
  slug: duneanalytics-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duneanalytics-com/openapi/_ae-authored/duneanalytics-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not use bots, crawlers, scrapers, or other automated means to access or collect data or other content from or otherwise interact with the Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Dune may share Inputs and related context with third-party artificial intelligence service providers to provide Outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://dune.com/llms.txt
    x-probed: https://duneanalytics.com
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
name: Dune Analytics
provenance_date: '2026-11-09'
provider_name: Dune Analytics
provider_slug: duneanalytics-com
slug: duneanalytics-com-ai-preferences
source_date: '2026-11-09'
source_filename: duneanalytics-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dune.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dune Analytics\naid: duneanalytics-com\nurl: https://dune.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Dune may share Inputs and related context with third-party artificial intelligence service providers to\n    provide Outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not use bots, crawlers, scrapers, or other automated means to access or collect data or other content\n    from or otherwise interact with the Service.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dune.com/llms.txt\n  x-probed: https://duneanalytics.com\n"
source_yaml_url: https://artifacts.apis.io/duneanalytics-com/ai-preferences/duneanalytics-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Dune Analytics's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Blockchain
- Data
- Analytics
- Cryptocurrency
---
