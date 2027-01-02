---
api_specs:
- filename: caleralabs-com-openapi-generated.yml
  format: yaml
  label: Calera Labs API
  slug: caleralabs-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caleralabs-com/openapi/_ae-authored/caleralabs-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Malicious network scanning, CSAM, illegal state generation, denial-of-service, lattice adversarial poisoning.
  agent_onboarding:
    stance: allowed
    text: The browsing agent completes free signup itself.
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
    llms_txt_url: https://caleralabs.com/llms.txt
    x-probed: https://caleralabs.com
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
name: Calera Labs
provenance_date: '2026-11-09'
provider_name: Calera Labs
provider_slug: caleralabs-com
slug: caleralabs-com-ai-preferences
source_date: '2026-11-09'
source_filename: caleralabs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caleralabs.com/legal/a2b-tos.json
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calera Labs\naid: caleralabs-com\nurl: https://caleralabs.com/legal/a2b-tos.json\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: The browsing agent completes free signup itself.\nagent_actions:\n  stance: conditional\n  text: Malicious network scanning, CSAM, illegal state generation, denial-of-service, lattice adversarial poisoning.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: https://caleralabs.com/llms.txt\n  x-probed: https://caleralabs.com\n"
source_yaml_url: https://artifacts.apis.io/caleralabs-com/ai-preferences/caleralabs-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Calera Labs's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- LLM
- Infrastructure
- Finance Sec
- Patent Sec
- ICX
- Company
---
