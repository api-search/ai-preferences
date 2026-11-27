---
api_specs:
- filename: partnerpage-openapi-generated.yml
  format: yaml
  label: PartnerPage API
  slug: partnerpage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partnerpage/openapi/_ae-authored/partnerpage-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (vii) scrape or access the PartnerPage Directory Service via any bot, web crawler or non-human user;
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
    x-probed: https://www.partnerpage.io
  train_ai:
    stance: conditional
    text: PartnerPage shall have the right to collect, examine, extract, model, manipulate, aggregate, collate, analyze, create analysis using, reproduce and otherwise use, on a de-identified basis, any information, including, without limitation, statistical usage information
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PartnerPage
provenance_date: '2026-11-10'
provider_name: PartnerPage
provider_slug: partnerpage
slug: partnerpage-ai-preferences
source_date: '2026-11-10'
source_filename: partnerpage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.partnerpage.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PartnerPage\naid: partnerpage\nurl: https://www.partnerpage.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: PartnerPage shall have the right to collect, examine, extract, model, manipulate, aggregate, collate, analyze,\n    create analysis using, reproduce and otherwise use, on a de-identified basis, any information, including, without\n    limitation, statistical usage information\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ (vii) scrape or access the PartnerPage Directory Service via any bot, web crawler or non-human user;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.partnerpage.io\n"
source_yaml_url: https://artifacts.apis.io/partnerpage/ai-preferences/partnerpage-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from PartnerPage's own page on 2026-11-10.
synthetic: false
tags:
- Partners
- Directory
- Software-as-a-Service
- B2B
- No-Code
---
