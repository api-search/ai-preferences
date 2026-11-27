---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any robot, spider, or other automated means to access the Service for any purpose without our express written permission, except through the interfaces we publish for AI agents (such as our MCP server, our A2A agent and Agent Ready Report), used as documented.
  agent_onboarding:
    stance: conditional
    text: If you, or an AI agent acting for you, obtain credentials to use our AI-agent interfaces (for example a client registration, an access token or a verified agent registration), keep them secure.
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
    llms_txt_url: https://agenticplug.ai/llms.txt
    x-probed: https://agenticplug.ai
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
name: agenticplug.ai
provenance_date: '2026-11-09'
provider_name: agenticplug.ai
provider_slug: agenticplug-ai
slug: agenticplug-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agenticplug-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agenticplug.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agenticplug.ai\naid: agenticplug-ai\nurl: https://agenticplug.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: If you, or an AI agent acting for you, obtain credentials to use our AI-agent interfaces (for example a\n    client registration, an access token or a verified agent registration), keep them secure.\nagent_actions:\n  stance: conditional\n  text: Use any robot, spider, or other automated means to access the Service\
  \ for any purpose without our express\n    written permission, except through the interfaces we publish for AI agents (such as our MCP server, our A2A\n    agent and Agent Ready Report), used as documented.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agenticplug.ai/llms.txt\n  x-probed: https://agenticplug.ai\n"
source_yaml_url: https://artifacts.apis.io/agenticplug-ai/ai-preferences/agenticplug-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from agenticplug.ai's own page on 2026-11-09.
synthetic: false
tags:
- AI Search Optimization
- Answer Engine Optimization
- Generative Engine Optimization
- Agentic Commerce
- Marketing
---
