---
api_specs:
- filename: probabl-anthropic-compatible-agent-api-openapi.yml
  format: yaml
  label: Probabl Anthropic Compatible Agent API
  slug: probabl-anthropic-compatible-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-anthropic-compatible-agent-api-openapi.yml
- filename: probabl-health-api-openapi.yml
  format: yaml
  label: Probabl Health API
  slug: probabl-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-health-api-openapi.yml
- filename: probabl-identity-api-openapi.yml
  format: yaml
  label: Probabl Identity API
  slug: probabl-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-identity-api-openapi.yml
- filename: probabl-liveness-api-openapi.yml
  format: yaml
  label: Probabl Liveness API
  slug: probabl-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-liveness-api-openapi.yml
- filename: probabl-llm-provider-api-openapi.yml
  format: yaml
  label: Probabl LLM Provider API
  slug: probabl-llm-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-llm-provider-api-openapi.yml
- filename: probabl-openai-compatible-agent-api-openapi.yml
  format: yaml
  label: Probabl OpenAI Compatible Agent API
  slug: probabl-openai-compatible-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-openai-compatible-agent-api-openapi.yml
- filename: probabl-projects-api-openapi.yml
  format: yaml
  label: Probabl Projects API
  slug: probabl-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-projects-api-openapi.yml
- filename: probabl-readiness-api-openapi.yml
  format: yaml
  label: Probabl Readiness API
  slug: probabl-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probabl/openapi/probabl-readiness-api-openapi.yml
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
    x-probed: https://probabl.ai
  train_ai:
    stance: prohibited
    text: Probabl will not use your data to train its machine learning models or for any purpose other than providing the Service to you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Probabl
provenance_date: '2026-11-10'
provider_name: Probabl
provider_slug: probabl
slug: probabl-ai-preferences
source_date: '2026-11-10'
source_filename: probabl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.probabl.ai/legal/skore-eula/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Probabl\naid: probabl\nurl: https://www.probabl.ai/legal/skore-eula/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Probabl will not use your data to train its machine learning models or for any purpose other than providing\n    the Service to you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://probabl.ai\n"
source_yaml_url: https://artifacts.apis.io/probabl/ai-preferences/probabl-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Probabl's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Open Source
- Machine Learning
- Data Science
- scikit-learn
- MLOps
- Model Evaluation
- Experiment Tracking
- Agent Skills
- Artificial Intelligence
- Python
- France
---
