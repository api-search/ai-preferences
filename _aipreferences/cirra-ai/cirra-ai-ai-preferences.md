---
api_specs:
- filename: cirra-ai-openapi-generated.yml
  format: yaml
  label: Cirra AI API
  slug: cirra-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cirra-ai/openapi/_ae-authored/cirra-ai-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, scraper, or automated means to access the Services other than through documented APIs and within rate limits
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
    llms_txt_url: https://cirra.ai/llms.txt
    x-probed: https://cirra.ai
  train_ai:
    stance: prohibited
    text: We will not use Customer Content to train, fine-tune, or improve any foundation, general-purpose, or shared machine-learning model, and we contractually prohibit our subprocessors from doing so.
  train_genai:
    stance: prohibited
    text: We will not use Customer Content to train, fine-tune, or improve any foundation, general-purpose, or shared machine-learning model, and we contractually prohibit our subprocessors from doing so.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cirra AI
provenance_date: '2026-11-09'
provider_name: Cirra AI
provider_slug: cirra-ai
slug: cirra-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cirra-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cirra.ai/legal/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cirra AI\naid: cirra-ai\nurl: https://cirra.ai/legal/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use Customer Content to train, fine-tune, or improve any foundation, general-purpose, or shared\n    machine-learning model, and we contractually prohibit our subprocessors from doing so.\ntrain_genai:\n  stance: prohibited\n  text: We will not use Customer Content to train, fine-tune, or improve any foundation, general-purpose, or shared\n    machine-learning model, and we contractually prohibit our subprocessors from doing so.\nai_use:\n  stance: unstated\n  text: null\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any robot, scraper, or automated means to access the Services other than through documented APIs and\n    within rate limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cirra.ai/llms.txt\n  x-probed: https://cirra.ai\n"
source_yaml_url: https://artifacts.apis.io/cirra-ai/ai-preferences/cirra-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Cirra AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Salesforce
- MCP
- Admin
- Software-as-a-Service
---
