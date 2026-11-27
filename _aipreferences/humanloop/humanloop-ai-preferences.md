---
api_specs:
- filename: humanloop-datasets-api-openapi.yml
  format: yaml
  label: Humanloop Datasets API
  slug: humanloop-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-datasets-api-openapi.yml
- filename: humanloop-evaluators-api-openapi.yml
  format: yaml
  label: Humanloop Evaluators API
  slug: humanloop-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-evaluators-api-openapi.yml
- filename: humanloop-logs-api-openapi.yml
  format: yaml
  label: Humanloop Logs API
  slug: humanloop-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-logs-api-openapi.yml
- filename: humanloop-prompts-api-openapi.yml
  format: yaml
  label: Humanloop Prompts API
  slug: humanloop-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-prompts-api-openapi.yml
- filename: humanloop-sessions-api-openapi.yml
  format: yaml
  label: Humanloop Sessions API
  slug: humanloop-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-sessions-api-openapi.yml
- filename: humanloop-tools-api-openapi.yml
  format: yaml
  label: Humanloop Tools API
  slug: humanloop-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanloop/openapi/humanloop-tools-api-openapi.yml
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
    llms_txt_url: https://humanloop.com/llms.txt
    x-probed: https://humanloop.com
  train_ai:
    stance: allowed
    text: the Supplier may use the Customer Data to improve the performance and functionality of the Software to develop improvements, updates, upgrades, modifications, or derivative works thereof
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Humanloop
provenance_date: '2026-11-09'
provider_name: Humanloop
provider_slug: humanloop
slug: humanloop-ai-preferences
source_date: '2026-11-09'
source_filename: humanloop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://humanloop.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Humanloop\naid: humanloop\nurl: https://humanloop.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: the Supplier may use the Customer Data to improve the performance and functionality of the Software to develop\n    improvements, updates, upgrades, modifications, or derivative works thereof\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://humanloop.com/llms.txt\n  x-probed: https://humanloop.com\n"
source_yaml_url: https://artifacts.apis.io/humanloop/ai-preferences/humanloop-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Humanloop's own page on 2026-11-09.
synthetic: false
tags:
- LLM Platform
- Prompt Management
- Evaluation
- LLMOps
- Observability
- Datasets
- Prompts
- Tools
- Logs
- Multi-Provider
- Sunsetting
- Acquired
---
