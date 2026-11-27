---
api_specs:
- filename: harmonic-ai-companies-api-openapi.yml
  format: yaml
  label: Harmonic REST & GraphQL API
  slug: harmonic-rest-graphql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harmonic-ai/openapi/harmonic-ai-companies-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any automated system to access Harmonic Services in a manner that sends more request messages to Harmonic's servers than a human can reasonably produce in the same period of time by using a conventional online web browser.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You instruct and authorize Harmonic to process your User Content and other inputs using AI Features, including by transmitting them to AI Providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cdn.prod.website-files.com/6107b1101d4d3e748743f234/69aeeb8f09c598b6aea54692_3203dcb01b7ce60288a285eaf5611430_llms.txt
    x-probed: https://www.harmonic.ai
  train_ai:
    stance: allowed
    text: model training purposes, including training, fine-tuning, evaluating, and improving our machine learning and artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Harmonic.ai
provenance_date: '2026-11-09'
provider_name: Harmonic.ai
provider_slug: harmonic-ai
slug: harmonic-ai-ai-preferences
source_date: '2026-11-09'
source_filename: harmonic-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://harmonic.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Harmonic.ai\naid: harmonic-ai\nurl: https://harmonic.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: model training purposes, including training, fine-tuning, evaluating, and improving our machine learning\n    and artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You instruct and authorize Harmonic to process your User Content and other inputs using AI Features, including\n    by transmitting them to AI Providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: You will not use any automated system to access Harmonic Services in a manner that sends more request messages\n    to Harmonic's servers than a human can reasonably produce in the same period of time by using a conventional\n    online web browser.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/6107b1101d4d3e748743f234/69aeeb8f09c598b6aea54692_3203dcb01b7ce60288a285eaf5611430_llms.txt\n  x-probed: https://www.harmonic.ai\n"
source_yaml_url: https://artifacts.apis.io/harmonic-ai/ai-preferences/harmonic-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Harmonic.ai's own page on 2026-11-09.
synthetic: false
tags:
- Startup Intelligence
- Venture Capital
- Company Data
- People Data
- investor-data
- Funding Data
- Data Enrichment
- Sales Intelligence
- Market Intelligence
- GraphQL
- MCP
- Agent-Native
---
