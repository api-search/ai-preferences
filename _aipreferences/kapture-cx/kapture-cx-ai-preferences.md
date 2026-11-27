---
api_specs:
- filename: kapture-cx-openapi-generated.yml
  format: yaml
  label: Kapture CX API
  slug: kapture-cx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kapture-cx/openapi/_ae-authored/kapture-cx-openapi-generated.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://kapture.cx/llms.txt
    x-probed: https://kapture.cx
  train_ai:
    stance: conditional
    text: Unless Kapture CX receives your prior written consent, Kapture CX shall not access, process, or otherwise use Project Data other than as necessary to perform its obligations under this Agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kapture CX
provenance_date: '2026-11-09'
provider_name: Kapture CX
provider_slug: kapture-cx
slug: kapture-cx-ai-preferences
source_date: '2026-11-09'
source_filename: kapture-cx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kapture.cx/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kapture CX\naid: kapture-cx\nurl: https://www.kapture.cx/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless Kapture CX receives your prior written consent, Kapture CX shall not access, process, or otherwise\n    use Project Data other than as necessary to perform its obligations under this Agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kapture.cx/llms.txt\n  x-probed: https://kapture.cx\n"
source_yaml_url: https://artifacts.apis.io/kapture-cx/ai-preferences/kapture-cx-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Kapture CX's own page on 2026-11-09.
synthetic: false
tags:
- Customer Experience
- CRM
- Artificial Intelligence
- Automation
- Contact Center
---
