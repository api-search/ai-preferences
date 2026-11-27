---
api_specs:
- filename: walrus-protocol-routes-api-openapi.yml
  format: yaml
  label: Walrus Protocol Routes API
  slug: walrus-protocol-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walrus-protocol/openapi/walrus-protocol-routes-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Interface or download content from the Interface using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may connect Console to third-party tools, coding environments, and AI agents, including through our Model Context Protocol (MCP) server.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://walrus.xyz/llms.txt
    x-probed: https://www.walrus.xyz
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
name: Walrus Protocol
provenance_date: '2026-11-10'
provider_name: Walrus Protocol
provider_slug: walrus-protocol
slug: walrus-protocol-ai-preferences
source_date: '2026-11-10'
source_filename: walrus-protocol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.wal.app/docs/legal/walrus_general_tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Walrus Protocol\naid: walrus-protocol\nurl: https://docs.wal.app/docs/legal/walrus_general_tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may connect Console to third-party tools, coding environments, and AI agents, including through our\n    Model Context Protocol (MCP) server.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Interface or download content from the Interface using any engine, software,\n    tool,\
  \ agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://walrus.xyz/llms.txt\n  x-probed: https://www.walrus.xyz\n"
source_yaml_url: https://artifacts.apis.io/walrus-protocol/ai-preferences/walrus-protocol-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Walrus Protocol's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Infrastructure
- Storage
- Decentralized Storage
- Blockchain
- Web3
- Data
- Artificial Intelligence
- Sui
---
