---
api_specs:
- filename: assay-systems-com-free-api-openapi.yml
  format: yaml
  label: Assay Systems Free API
  slug: assay-systems-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assay-systems-com/openapi/assay-systems-com-free-api-openapi.yml
- filename: assay-systems-com-paid-api-openapi.yml
  format: yaml
  label: Assay Systems Paid API
  slug: assay-systems-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assay-systems-com/openapi/assay-systems-com-paid-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Search engine crawlers read without limit. Other automated readers have a daily allowance per site; beyond it, access requires a key.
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
    llms_txt_url: https://assay-systems.com/llms.txt
    x-probed: https://assay-systems.com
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
name: Assay Systems
provenance_date: '2026-11-09'
provider_name: Assay Systems
provider_slug: assay-systems-com
slug: assay-systems-com-ai-preferences
source_date: '2026-11-09'
source_filename: assay-systems-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assay-systems.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Assay Systems\naid: assay-systems-com\nurl: https://assay-systems.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Search engine crawlers read without limit. Other automated readers have a daily allowance per site; beyond\n    it, access requires a key.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://assay-systems.com/llms.txt\n  x-probed: https://assay-systems.com\n"
source_yaml_url: https://artifacts.apis.io/assay-systems-com/ai-preferences/assay-systems-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Assay Systems's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Government
- Contracts
- Intelligence
- Data
- Canada
---
