---
api_specs:
- filename: agentcentral-to-openapi-generated.yml
  format: yaml
  label: Agent Central API
  slug: agentcentral-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcentral-to/openapi/_ae-authored/agentcentral-to-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The Service allows AI agents to make changes to your Amazon account (bid updates, budget changes, keyword management, campaign toggles) via Amazon’s official APIs.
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
    llms_txt_url: https://agentcentral.to/llms.txt
    x-probed: https://agentcentral.to
  train_ai:
    stance: prohibited
    text: We do not use your Amazon seller data to train models or for advertising.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agent Central
provenance_date: '2026-11-09'
provider_name: Agent Central
provider_slug: agentcentral-to
slug: agentcentral-to-ai-preferences
source_date: '2026-11-09'
source_filename: agentcentral-to-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentcentral.to/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Central\naid: agentcentral-to\nurl: https://agentcentral.to/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Amazon seller data to train models or for advertising.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: The Service allows AI agents to make changes to your Amazon account (bid updates, budget changes, keyword\n    management, campaign toggles) via Amazon’s official APIs.\nagent_purchases:\n  stance: unstated\n \
  \ text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentcentral.to/llms.txt\n  x-probed: https://agentcentral.to\n"
source_yaml_url: https://artifacts.apis.io/agentcentral-to/ai-preferences/agentcentral-to-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Agent Central's own page on 2026-11-09.
synthetic: false
tags:
- E-Commerce
- Artificial Intelligence
- Automation
- Amazon
- Seller Central
---
