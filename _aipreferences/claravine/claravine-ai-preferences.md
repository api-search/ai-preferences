---
api_specs:
- filename: claravine-openapi-generated.yml
  format: yaml
  label: Claravine API
  slug: claravine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claravine/openapi/_ae-authored/claravine-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer agrees that Claravine shall provide artificial intelligence functionality (“AI Services”) to Customer in connection with the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.claravine.com
  train_ai:
    stance: conditional
    text: Customer agrees that Claravine may use the Customer Data for purposes of training the AI Services that are provided solely to Customer and for improving the Services that are provided to Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Claravine
provenance_date: '2026-11-09'
provider_name: Claravine
provider_slug: claravine
slug: claravine-ai-preferences
source_date: '2026-11-09'
source_filename: claravine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.claravine.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Claravine\naid: claravine\nurl: https://www.claravine.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer agrees that Claravine may use the Customer Data for purposes of training the AI Services that are\n    provided solely to Customer and for improving the Services that are provided to Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer agrees that Claravine shall provide artificial intelligence functionality (“AI Services”) to Customer\n    in connection with the Services.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.claravine.com\n"
source_yaml_url: https://artifacts.apis.io/claravine/ai-preferences/claravine-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Claravine's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Standards
- Marketing
- Software-as-a-Service
---
