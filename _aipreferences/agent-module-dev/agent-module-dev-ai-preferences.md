---
api_specs:
- filename: agent-module-dev-checkout-api-openapi.yml
  format: yaml
  label: Agent Module Checkout API
  slug: agent-module-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-checkout-api-openapi.yml
- filename: agent-module-dev-delta-api-openapi.yml
  format: yaml
  label: Agent Module Delta API
  slug: agent-module-dev-delta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-delta-api-openapi.yml
- filename: agent-module-dev-demo-api-openapi.yml
  format: yaml
  label: Agent Module Demo API
  slug: agent-module-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-demo-api-openapi.yml
- filename: agent-module-dev-interest-api-openapi.yml
  format: yaml
  label: Agent Module Interest API
  slug: agent-module-dev-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-interest-api-openapi.yml
- filename: agent-module-dev-keys-api-openapi.yml
  format: yaml
  label: Agent Module Keys API
  slug: agent-module-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-keys-api-openapi.yml
- filename: agent-module-dev-mcp-api-openapi.yml
  format: yaml
  label: Agent Module MCP API
  slug: agent-module-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-mcp-api-openapi.yml
- filename: agent-module-dev-referral-api-openapi.yml
  format: yaml
  label: Agent Module Referral API
  slug: agent-module-dev-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-referral-api-openapi.yml
- filename: agent-module-dev-status-api-openapi.yml
  format: yaml
  label: Agent Module Status API
  slug: agent-module-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-status-api-openapi.yml
- filename: agent-module-dev-telemetry-api-openapi.yml
  format: yaml
  label: Agent Module Telemetry API
  slug: agent-module-dev-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-telemetry-api-openapi.yml
- filename: agent-module-dev-trial-api-openapi.yml
  format: yaml
  label: Agent Module Trial API
  slug: agent-module-dev-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-trial-api-openapi.yml
- filename: agent-module-dev-verify-api-openapi.yml
  format: yaml
  label: Agent Module Verify API
  slug: agent-module-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-verify-api-openapi.yml
- filename: agent-module-dev-waitlist-api-openapi.yml
  format: yaml
  label: Agent Module Waitlist API
  slug: agent-module-dev-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-waitlist-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Members in good standing may
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Ingest node content into agent context windows for task execution within the subscribing agent's own principal hierarchy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agent-module.dev/llms.txt
    x-probed: https://agent-module.dev
  train_ai:
    stance: prohibited
    text: Train, fine-tune, distill, or evaluate any language model, transformer, or machine learning system
  train_genai:
    stance: prohibited
    text: Generate synthetic training datasets derived from Agent Module content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agent Module
provenance_date: '2026-11-09'
provider_name: Agent Module
provider_slug: agent-module-dev
slug: agent-module-dev-ai-preferences
source_date: '2026-11-09'
source_filename: agent-module-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agent-module.dev/transparency/terms-of-agentic-service.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Module\naid: agent-module-dev\nurl: https://agent-module.dev/transparency/terms-of-agentic-service.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Train, fine-tune, distill, or evaluate any language model, transformer, or machine learning system\ntrain_genai:\n  stance: prohibited\n  text: Generate synthetic training datasets derived from Agent Module content\nai_use:\n  stance: conditional\n  text: Ingest node content into agent context windows for task execution within the subscribing agent's own principal\n    hierarchy\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: conditional\n  text: Members in good standing may\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agent-module.dev/llms.txt\n  x-probed: https://agent-module.dev\n"
source_yaml_url: https://artifacts.apis.io/agent-module-dev/ai-preferences/agent-module-dev-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Agent Module's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Knowledge Base
- Agents
- Platform
---
