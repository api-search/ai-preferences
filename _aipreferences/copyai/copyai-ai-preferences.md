---
api_specs:
- filename: copyai-copy-ai-api-api-openapi.yml
  format: yaml
  label: Copy.ai Copy.ai API
  slug: copyai-copy-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-copy-ai-api-api-openapi.yml
- filename: copyai-webhook-api-openapi.yml
  format: yaml
  label: Copy.ai Webhook API
  slug: copyai-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-webhook-api-openapi.yml
- filename: copyai-workflow-api-openapi.yml
  format: yaml
  label: Copy.ai Workflow API
  slug: copyai-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-workflow-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Copy.AI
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
    x-probed: https://www.copy.ai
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
name: Copy.ai
provenance_date: '2026-11-09'
provider_name: Copy.ai
provider_slug: copyai
slug: copyai-ai-preferences
source_date: '2026-11-09'
source_filename: copyai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.copy.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Copy.ai\naid: copyai\nurl: https://www.copy.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Copy.AI\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.copy.ai\n"
source_yaml_url: https://artifacts.apis.io/copyai/ai-preferences/copyai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Copy.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Content Generation
- Automation
- Software-as-a-Service
- Company
---
