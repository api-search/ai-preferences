---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape, or attempt to circumvent rate limits, authentication, or audit controls on the Platform or the MCP server.
  agent_onboarding:
    stance: conditional
    text: Free accounts are required to query public-data tools through the MCP server; there is no anonymous access.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform supports natural-language queries through Claude, ChatGPT, and other MCP-compatible clients.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://demiton.io/llms.txt
    x-probed: https://demiton.io
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train public AI models, fine-tune third-party large-language-models, or build features made available to customers outside your organisation.
  train_genai:
    stance: prohibited
    text: We do not use Customer Data to train public AI models, fine-tune third-party large-language-models, or build features made available to customers outside your organisation.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Demiton
provenance_date: '2026-11-09'
provider_name: Demiton
provider_slug: demiton-io
slug: demiton-io-ai-preferences
source_date: '2026-11-09'
source_filename: demiton-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://demiton.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Demiton\naid: demiton-io\nurl: https://demiton.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train public AI models, fine-tune third-party large-language-models, or build\n    features made available to customers outside your organisation.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Data to train public AI models, fine-tune third-party large-language-models, or build\n    features made available to customers outside your organisation.\nai_use:\n  stance: allowed\n  text: The Platform supports natural-language\
  \ queries through Claude, ChatGPT, and other MCP-compatible clients.\nagent_onboarding:\n  stance: conditional\n  text: Free accounts are required to query public-data tools through the MCP server; there is no anonymous access.\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape, or attempt to circumvent rate limits, authentication, or audit controls on the\n    Platform or the MCP server.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://demiton.io/llms.txt\n  x-probed: https://demiton.io\n"
source_yaml_url: https://artifacts.apis.io/demiton-io/ai-preferences/demiton-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from Demiton's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Civil Engineering
- Project Management
- Compliance
- MCP
- Artificial Intelligence
- Open Contracting
---
