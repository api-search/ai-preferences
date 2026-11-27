---
api_specs:
- filename: eng-api
  format: yaml
  label: TrojAI Platform API
  slug: trojai-platform-api
  spec_type: OpenAPI
  url: https://docs.troj.ai/reference/eng-api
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
    llms_txt_url: null
    x-probed: https://troj.ai
  train_ai:
    stance: prohibited
    text: TrojAI will not seek to derive, reproduce, or otherwise utilize any Subscriber content, including data or models, for purposes other than processing and rendering the Subscriber’s content
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TrojAI
provenance_date: '2026-11-10'
provider_name: TrojAI
provider_slug: trojai
slug: trojai-ai-preferences
source_date: '2026-11-10'
source_filename: trojai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://troj.ai/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TrojAI\naid: trojai\nurl: https://troj.ai/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: TrojAI will not seek to derive, reproduce, or otherwise utilize any Subscriber content, including data or\n    models, for purposes other than processing and rendering the Subscriber’s content\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://troj.ai\n"
source_yaml_url: https://artifacts.apis.io/trojai/ai-preferences/trojai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from TrojAI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- AI Security
- Machine Learning
- LLM Security
- Red Teaming
- AI Firewall
- Prompt Injection
- Model Risk
- MLOps
- AI Agents
---
