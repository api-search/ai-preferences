---
api_specs:
- filename: fastino-labs-anthropic-compat-api-openapi.yml
  format: yaml
  label: Fastino Labs Anthropic Compat API
  slug: fastino-labs-anthropic-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-anthropic-compat-api-openapi.yml
- filename: fastino-labs-inference-api-openapi.yml
  format: yaml
  label: Fastino Labs Inference API
  slug: fastino-labs-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-inference-api-openapi.yml
- filename: fastino-labs-inference-history-api-openapi.yml
  format: yaml
  label: Fastino Labs Inference History API
  slug: fastino-labs-inference-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-inference-history-api-openapi.yml
- filename: fastino-labs-openai-compat-api-openapi.yml
  format: yaml
  label: Fastino Labs Openai Compat API
  slug: fastino-labs-openai-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-openai-compat-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Fastino, Inc. reserves the right to deny, suspend, or terminate service to any user, organization, or team that it identifies, in its sole discretion, as engaging in malicious use, operating bot accounts
  agent_onboarding:
    stance: prohibited
    text: Violations of this policy will result in the immediate and permanent termination of all associated accounts
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://fastino.ai/llms.txt
    x-probed: https://www.fastino.ai
  train_ai:
    stance: conditional
    text: Where this feature is available for your plan (currently Pro plans and above), you may opt out of having your content used to train Fastino, Inc.'s platform-wide models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fastino Labs
provenance_date: '2026-11-09'
provider_name: Fastino Labs
provider_slug: fastino-labs
slug: fastino-labs-ai-preferences
source_date: '2026-11-09'
source_filename: fastino-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agent.fastino.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fastino Labs\naid: fastino-labs\nurl: https://agent.fastino.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Where this feature is available for your plan (currently Pro plans and above), you may opt out of having\n    your content used to train Fastino, Inc.'s platform-wide models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Violations of this policy will result in the immediate and permanent termination of all associated accounts\nagent_actions:\n  stance: prohibited\n  text: Fastino,\
  \ Inc. reserves the right to deny, suspend, or terminate service to any user, organization, or team\n    that it identifies, in its sole discretion, as engaging in malicious use, operating bot accounts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fastino.ai/llms.txt\n  x-probed: https://www.fastino.ai\n"
source_yaml_url: https://artifacts.apis.io/fastino-labs/ai-preferences/fastino-labs-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Fastino Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Small Language Models
- Fine-Tuning
- Inference
- Named Entity Recognition
- Information Extraction
- LLM
- Agents
- PII Detection
- Model Training
- Foundation Models
---
