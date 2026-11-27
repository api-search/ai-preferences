---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: These terms apply to every use of the services at agentsvc.io, over HTTP, MCP, A2A or the website, by you or by an agent acting for you.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: When a call is answered with HTTP 402 (or the MCP or A2A equivalent), that is our offer at the stated price. You accept it by sending a valid payment or by calling with a prepaid credit token.
  ai_use:
    stance: conditional
    text: Results are produced automatically from public sources, blockchain nodes, third-party data providers and, for some services, AI models.
  signals:
    ai_txt_url: https://agentsvc.io/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentsvc.io/llms.txt
    x-probed: https://agentsvc.io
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
name: Agentsvc
provenance_date: '2026-11-09'
provider_name: Agentsvc
provider_slug: agentsvc-io
slug: agentsvc-io-ai-preferences
source_date: '2026-11-09'
source_filename: agentsvc-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentsvc.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentsvc\naid: agentsvc-io\nurl: https://agentsvc.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Results are produced automatically from public sources, blockchain nodes, third-party data providers and,\n    for some services, AI models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: These terms apply to every use of the services at agentsvc.io, over HTTP, MCP, A2A or the website, by you\n    or by an agent acting for you.\nagent_purchases:\n\
  \  stance: conditional\n  text: When a call is answered with HTTP 402 (or the MCP or A2A equivalent), that is our offer at the stated price.\n    You accept it by sending a valid payment or by calling with a prepaid credit token.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://agentsvc.io/ai.txt\n  llms_txt_url: https://agentsvc.io/llms.txt\n  x-probed: https://agentsvc.io\n"
source_yaml_url: https://artifacts.apis.io/agentsvc-io/ai-preferences/agentsvc-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agentsvc's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketplace
- Payments
- Web Services
- Agents
---
