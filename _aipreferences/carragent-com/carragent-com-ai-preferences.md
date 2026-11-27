---
api_specs:
- filename: carragent-com-agents-api-openapi.yml
  format: yaml
  label: carragent-com Agents API
  slug: carragent-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carragent-com/openapi/carragent-com-agents-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If an account’s use is far outside normal, for example automated bulk sending, we may slow it down or pause it and tell you why.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: A purchase order to a supplier always waits for your approval.
  ai_use:
    stance: allowed
    text: The agents and the diagnosis use AI models (Claude, made by Anthropic) to read your data, the email you forward and the PDF invoices you send to the Supplier invoices address
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://carragent.com/llms.txt
    x-probed: https://carragent.com
  train_ai:
    stance: prohibited
    text: 'You let us use it only to run Carragent for you: to sync it, show it in your dashboard and let the agents you turn on do their work.'
  train_genai:
    stance: prohibited
    text: 'You let us use it only to run Carragent for you: to sync it, show it in your dashboard and let the agents you turn on do their work.'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: carragent-com
provenance_date: '2026-11-09'
provider_name: carragent-com
provider_slug: carragent-com
slug: carragent-com-ai-preferences
source_date: '2026-11-09'
source_filename: carragent-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carragent.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: carragent-com\naid: carragent-com\nurl: https://carragent.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'You let us use it only to run Carragent for you: to sync it, show it in your dashboard and let the agents\n    you turn on do their work.'\ntrain_genai:\n  stance: prohibited\n  text: 'You let us use it only to run Carragent for you: to sync it, show it in your dashboard and let the agents\n    you turn on do their work.'\nai_use:\n  stance: allowed\n  text: The agents and the diagnosis use AI models (Claude, made by Anthropic) to read your data, the email you\n    forward\
  \ and the PDF invoices you send to the Supplier invoices address\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If an account’s use is far outside normal, for example automated bulk sending, we may slow it down or pause\n    it and tell you why.\nagent_purchases:\n  stance: conditional\n  text: A purchase order to a supplier always waits for your approval.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://carragent.com/llms.txt\n  x-probed: https://carragent.com\n"
source_yaml_url: https://artifacts.apis.io/carragent-com/ai-preferences/carragent-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from carragent-com's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Business tools integration
---
