---
api_specs:
- filename: subq-openapi-generated.yml
  format: yaml
  label: Subquadratic API
  slug: subq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subq/openapi/_ae-authored/subq-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Extract data or Output programmatically in violation of our rate limits or documentation
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including submitting prompts to and receiving completions from our models
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://subq.ai
  train_ai:
    stance: prohibited
    text: We do not train on Customer Content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Subquadratic
provenance_date: '2026-11-10'
provider_name: Subquadratic
provider_slug: subq
slug: subq-ai-preferences
source_date: '2026-11-10'
source_filename: subq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://subq.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Subquadratic\naid: subq\nurl: https://subq.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train on Customer Content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including submitting prompts to and receiving completions from our models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Extract data or Output programmatically in violation of our rate limits or documentation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://subq.ai\n"
source_yaml_url: https://artifacts.apis.io/subq/ai-preferences/subq-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Subquadratic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Enterprise
- Decision Models
- Long Context
---
