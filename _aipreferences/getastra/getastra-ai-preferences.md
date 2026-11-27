---
api_specs:
- filename: getastra-openapi-generated.yml
  format: yaml
  label: Astra Pentest API
  slug: getastra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getastra/openapi/_ae-authored/getastra-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use deep-links, page-scrape, robot, spider or other automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to increase traffic to the Application/Website/Services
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
    llms_txt_url: https://www.getastra.com/llms.txt
    x-probed: https://www.getastra.com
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
name: Astra Pentest
provenance_date: '2026-11-09'
provider_name: Astra Pentest
provider_slug: getastra
slug: getastra-ai-preferences
source_date: '2026-11-09'
source_filename: getastra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getastra.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Astra Pentest\naid: getastra\nurl: https://www.getastra.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use deep-links, page-scrape, robot, spider or other automatic device, program, algorithm or methodology,\n    or any similar or equivalent manual process, to increase traffic to the Application/Website/Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.getastra.com/llms.txt\n  x-probed: https://www.getastra.com\n"
source_yaml_url: https://artifacts.apis.io/getastra/ai-preferences/getastra-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Astra Pentest's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Penetration Testing
- Cloud
---
