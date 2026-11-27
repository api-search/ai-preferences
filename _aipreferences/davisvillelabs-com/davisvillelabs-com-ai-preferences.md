---
api_specs:
- filename: davisvillelabs-com-agent-api-openapi.yml
  format: yaml
  label: davisvillelabs-com Agent API
  slug: davisvillelabs-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/davisvillelabs-com/openapi/davisvillelabs-com-agent-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Authorized API, MCP, search, indexing, and agent access is permitted only within the published interface, rate, payment, and usage rules.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Paid machine actions require the explicit human or organizational authorization required by the applicable product and payment flow; merely discovering a checkout URL or receiving a payment challenge is not authorization to spend.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://davisvillelabs.com/llms.txt
    x-probed: https://davisvillelabs.com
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
name: davisvillelabs-com
provenance_date: '2026-11-09'
provider_name: davisvillelabs-com
provider_slug: davisvillelabs-com
slug: davisvillelabs-com-ai-preferences
source_date: '2026-11-09'
source_filename: davisvillelabs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://davisvillelabs.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: davisvillelabs-com\naid: davisvillelabs-com\nurl: https://davisvillelabs.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Authorized API, MCP, search, indexing, and agent access is permitted only within the published interface,\n    rate, payment, and usage rules.\nagent_purchases:\n  stance: conditional\n  text: Paid machine actions require the explicit human or organizational authorization\
  \ required by the applicable\n    product and payment flow; merely discovering a checkout URL or receiving a payment challenge is not authorization\n    to spend.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://davisvillelabs.com/llms.txt\n  x-probed: https://davisvillelabs.com\n"
source_yaml_url: https://artifacts.apis.io/davisvillelabs-com/ai-preferences/davisvillelabs-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from davisvillelabs-com's own page on 2026-11-09.
synthetic: false
tags:
- Software
- Artificial Intelligence
- Education
- Bitcoin
- Analytics
---
