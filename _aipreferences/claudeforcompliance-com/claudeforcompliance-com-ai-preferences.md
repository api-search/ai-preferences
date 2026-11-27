---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access through our MCP server is permitted. The MCP server exists so that AI assistants can query the Service on your behalf, and that use is welcome within its rate limits and daily capacity.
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
    llms_txt_url: https://claudeforcompliance.com/llms.txt
    x-probed: https://claudeforcompliance.com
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
name: Claude for Compliance
provenance_date: '2026-11-09'
provider_name: Claude for Compliance
provider_slug: claudeforcompliance-com
slug: claudeforcompliance-com-ai-preferences
source_date: '2026-11-09'
source_filename: claudeforcompliance-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://claudeforcompliance.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Claude for Compliance\naid: claudeforcompliance-com\nurl: https://claudeforcompliance.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access through our MCP server is permitted. The MCP server exists so that AI assistants can query\n    the Service on your behalf, and that use is welcome within its rate limits and daily capacity.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://claudeforcompliance.com/llms.txt\n  x-probed: https://claudeforcompliance.com\n"
source_yaml_url: https://artifacts.apis.io/claudeforcompliance-com/ai-preferences/claudeforcompliance-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Claude for Compliance's own page on 2026-11-09.
synthetic: false
tags:
- Mortgage Compliance
- Compliance API
- AI Governance
---
