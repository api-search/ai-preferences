---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means, including bots, scrapers, or spiders, to access or collect data from the Website (besides via the provided REST API) without our prior written consent (excluding if you are a major search engine)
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
    content_signals: true
    llms_txt_url: https://www.pulsemcp.com/llms.txt
    x-probed: https://www.pulsemcp.com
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
name: PulseMCP
provenance_date: '2026-11-10'
provider_name: PulseMCP
provider_slug: pulsemcp
slug: pulsemcp-ai-preferences
source_date: '2026-11-10'
source_filename: pulsemcp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pulsemcp.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PulseMCP\naid: pulsemcp\nurl: https://www.pulsemcp.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means, including bots, scrapers, or spiders, to access or collect data from the Website\n    (besides via the provided REST API) without our prior written consent (excluding if you are a major search engine)\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.pulsemcp.com/llms.txt\n  x-probed: https://www.pulsemcp.com\n"
source_yaml_url: https://artifacts.apis.io/pulsemcp/ai-preferences/pulsemcp-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PulseMCP's own page on 2026-11-10.
synthetic: false
tags:
- MCP
- AI Agents
- Agentic Engineering
- Directory
- Registry
- Community
- Developer Tools
- LLM Tooling
- Newsletters
---
