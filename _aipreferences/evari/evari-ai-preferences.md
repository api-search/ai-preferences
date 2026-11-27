---
api_specs:
- filename: evari-quotes-api-openapi.yml
  format: yaml
  label: Evari Quotes API
  slug: evari-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evari/openapi/evari-quotes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in unauthorised web or data scraping via any means including through any software that simulates human activity, a bot or web crawler.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may provide you with use of AI assistance features and are not responsible for the AI features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.evari.tech/llms.txt
    x-probed: https://evari.tech
  train_ai:
    stance: prohibited
    text: We will not train AI models using AI Customer Content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Evari
provenance_date: '2026-11-09'
provider_name: Evari
provider_slug: evari
slug: evari-ai-preferences
source_date: '2026-11-09'
source_filename: evari-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.evari.tech/legal#terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Evari\naid: evari\nurl: https://www.evari.tech/legal#terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not train AI models using AI Customer Content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may provide you with use of AI assistance features and are not responsible for the AI features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in unauthorised web or data scraping via any means including through any software that simulates\n    human activity, a bot or web crawler.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.evari.tech/llms.txt\n  x-probed: https://evari.tech\n"
source_yaml_url: https://artifacts.apis.io/evari/ai-preferences/evari-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Evari's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Australia
- Insurtech
- Policy Administration
- Core Systems
- Property and Casualty
- Underwriting
- Claims
- Brokerage
- MGA
- Artificial Intelligence
- Quoting
- Endorsements
---
