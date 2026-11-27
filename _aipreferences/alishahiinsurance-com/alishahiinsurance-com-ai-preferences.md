---
api_specs:
- filename: alishahiinsurance-com-agent-api-openapi.yml
  format: yaml
  label: Alishahi Insurance Agent API
  slug: alishahiinsurance-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alishahiinsurance-com/openapi/alishahiinsurance-com-agent-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: It sends me a request only after you confirm you want to be contacted.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You can ask an AI assistant that connects to this site, such as ChatGPT, to look up the coverages I offer and send me a quote request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://alishahiinsurance.com/llms.txt
    x-probed: https://alishahiinsurance.com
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
name: Alishahi Insurance
provenance_date: '2026-11-09'
provider_name: Alishahi Insurance
provider_slug: alishahiinsurance-com
slug: alishahiinsurance-com-ai-preferences
source_date: '2026-11-09'
source_filename: alishahiinsurance-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alishahiinsurance.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alishahi Insurance\naid: alishahiinsurance-com\nurl: https://alishahiinsurance.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You can ask an AI assistant that connects to this site, such as ChatGPT, to look up the coverages I offer\n    and send me a quote request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: It sends me a request only after you confirm you want to be contacted.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alishahiinsurance.com/llms.txt\n  x-probed: https://alishahiinsurance.com\n"
source_yaml_url: https://artifacts.apis.io/alishahiinsurance-com/ai-preferences/alishahiinsurance-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Alishahi Insurance's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Brokerage
- Beverly Hills
- California
- United States
---
