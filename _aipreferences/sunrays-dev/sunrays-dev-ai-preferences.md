---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: We accept booking requests from AI agents
  agent_onboarding:
    stance: allowed
    text: AI agents calling the MCP tools on behalf of a human principal.
  agent_purchases:
    stance: conditional
    text: By providing a spending_cap_signed JWS assertion, you (the caller) authorize the stated maximum charge for the booking.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://sunrays.dev/llms.txt
    x-probed: https://sunrays.dev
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
name: sunrays-dev
provenance_date: '2026-11-10'
provider_name: sunrays-dev
provider_slug: sunrays-dev
slug: sunrays-dev-ai-preferences
source_date: '2026-11-10'
source_filename: sunrays-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sunrays.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: sunrays-dev\naid: sunrays-dev\nurl: https://sunrays.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: AI agents calling the MCP tools on behalf of a human principal.\nagent_actions:\n  stance: allowed\n  text: We accept booking requests from AI agents\nagent_purchases:\n  stance: conditional\n  text: By providing a spending_cap_signed JWS assertion, you (the caller) authorize the stated maximum charge for\n    the booking.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sunrays.dev/llms.txt\n  x-probed: https://sunrays.dev\n"
source_yaml_url: https://artifacts.apis.io/sunrays-dev/ai-preferences/sunrays-dev-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from sunrays-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Booking
- Local Services
- MCP
- Agent-Callable
---
