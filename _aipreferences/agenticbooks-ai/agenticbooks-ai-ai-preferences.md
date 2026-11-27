---
api_specs:
- filename: agenticbooks-ai-openapi-generated.yml
  format: yaml
  label: AgenticBooks API
  slug: agenticbooks-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticbooks-ai/openapi/_ae-authored/agenticbooks-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for the AI agents and tools you connect and for any action they take through your credentials.
  agent_onboarding:
    stance: conditional
    text: authorizing an AI agent or OAuth connector (for example, a Claude connector to our MCP server) each constitute acceptance of these Terms on behalf of your organization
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
    llms_txt_url: https://www.agenticbooks.ai/llms.txt
    x-probed: https://agenticbooks.ai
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
name: AgenticBooks
provenance_date: '2026-11-09'
provider_name: AgenticBooks
provider_slug: agenticbooks-ai
slug: agenticbooks-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agenticbooks-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agenticbooks.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgenticBooks\naid: agenticbooks-ai\nurl: https://www.agenticbooks.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: authorizing an AI agent or OAuth connector (for example, a Claude connector to our MCP server) each constitute\n    acceptance of these Terms on behalf of your organization\nagent_actions:\n  stance: conditional\n  text: You are responsible for the AI agents and tools you connect and for any action they take through your credentials.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.agenticbooks.ai/llms.txt\n  x-probed: https://agenticbooks.ai\n"
source_yaml_url: https://artifacts.apis.io/agenticbooks-ai/ai-preferences/agenticbooks-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AgenticBooks's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Bookkeeping
- Finance
- Automation
- Software-as-a-Service
---
