---
api_specs:
- filename: sail-research-batches-api-api-openapi.yml
  format: yaml
  label: Sail Research Batches API
  slug: sail-research-batches-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-batches-api-api-openapi.yml
- filename: sail-research-chat-completions-api-api-openapi.yml
  format: yaml
  label: Sail Research Chat Completions API
  slug: sail-research-chat-completions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-chat-completions-api-api-openapi.yml
- filename: sail-research-messages-api-api-openapi.yml
  format: yaml
  label: Sail Research Messages API
  slug: sail-research-messages-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-messages-api-api-openapi.yml
- filename: sail-research-models-api-api-openapi.yml
  format: yaml
  label: Sail Research Models API
  slug: sail-research-models-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-models-api-api-openapi.yml
- filename: sail-research-responses-api-api-openapi.yml
  format: yaml
  label: Sail Research Responses API
  slug: sail-research-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sail-research/openapi/sail-research-responses-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (l) send, or enable anyone to send, unsolicited commercial or bulk email or other messages (spam)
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
    llms_txt_url: https://www.sailresearch.com/llms.txt
    x-probed: https://www.sailresearch.com
  train_ai:
    stance: conditional
    text: Sail will not use Customer Data (including Inputs and Outputs) to train, fine-tune, or improve any artificial intelligence or machine-learning model, except (a) with Customer’s express opt-in consent, or (b) as necessary to provide the Services to Customer at Customer’s direction
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sail Research
provenance_date: '2026-11-10'
provider_name: Sail Research
provider_slug: sail-research
slug: sail-research-ai-preferences
source_date: '2026-11-10'
source_filename: sail-research-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sailresearch.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sail Research\naid: sail-research\nurl: https://www.sailresearch.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Sail will not use Customer Data (including Inputs and Outputs) to train, fine-tune, or improve any artificial\n    intelligence or machine-learning model, except (a) with Customer’s express opt-in consent, or (b) as necessary\n    to provide the Services to Customer at Customer’s direction\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: (l) send, or enable anyone to send, unsolicited commercial or bulk email or other messages (spam)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sailresearch.com/llms.txt\n  x-probed: https://www.sailresearch.com\n"
source_yaml_url: https://artifacts.apis.io/sail-research/ai-preferences/sail-research-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sail Research's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- Agents
- Machine Learning
- Developer Tools
- Open Source Models
- Infrastructure
---
