---
api_specs:
- filename: entrypointai-collaborators-api-openapi.yml
  format: yaml
  label: Entry Point AI Collaborators API
  slug: entrypointai-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-collaborators-api-openapi.yml
- filename: entrypointai-entry-point-ai-api-api-openapi.yml
  format: yaml
  label: Entry Point AI Entry Point AI API
  slug: entrypointai-entry-point-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-entry-point-ai-api-api-openapi.yml
- filename: entrypointai-websites-api-openapi.yml
  format: yaml
  label: Entry Point AI Websites API
  slug: entrypointai-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-websites-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Services
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.entrypointai.com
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
name: Entry Point AI
provenance_date: '2026-11-09'
provider_name: Entry Point AI
provider_slug: entrypointai
slug: entrypointai-ai-preferences
source_date: '2026-11-09'
source_filename: entrypointai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.termly.io/policy-viewer/policy.html?policyUUID=00d854df-283b-498d-a71f-353e06f4d227
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Entry Point AI\naid: entrypointai\nurl: https://app.termly.io/policy-viewer/policy.html?policyUUID=00d854df-283b-498d-a71f-353e06f4d227\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or\n    distribute any automated system, including\
  \ without limitation, any spider, robot, cheat utility, scraper, or\n    offline reader that accesses the Services\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.entrypointai.com\n"
source_yaml_url: https://artifacts.apis.io/entrypointai/ai-preferences/entrypointai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Entry Point AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Machine Learning
- Data Engineering
- Software-as-a-Service
---
