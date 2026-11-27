---
api_specs:
- filename: agentbuilders-app-openapi-generated.yml
  format: yaml
  label: AgentBuilders API
  slug: agentbuilders-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbuilders-app/openapi/_ae-authored/agentbuilders-app-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Transmit spam, unsolicited bulk messages, or automated scraping at abusive volumes.
  agent_onboarding:
    stance: allowed
    text: Agent-driven deploy flows where AI agents can publish applications via API on behalf of users.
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
    llms_txt_url: null
    x-probed: https://agentbuilders.app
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
name: AgentBuilders
provenance_date: '2026-11-09'
provider_name: AgentBuilders
provider_slug: agentbuilders-app
slug: agentbuilders-app-ai-preferences
source_date: '2026-11-09'
source_filename: agentbuilders-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentbuilders.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentBuilders\naid: agentbuilders-app\nurl: https://agentbuilders.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Agent-driven deploy flows where AI agents can publish applications via API on behalf of users.\nagent_actions:\n  stance: conditional\n  text: Transmit spam, unsolicited bulk messages, or automated scraping at abusive volumes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://agentbuilders.app\n"
source_yaml_url: https://artifacts.apis.io/agentbuilders-app/ai-preferences/agentbuilders-app-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AgentBuilders's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Deployment
- Agents
- Automation
- Company
---
