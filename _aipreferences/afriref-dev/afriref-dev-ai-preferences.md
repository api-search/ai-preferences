---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The same paid tools are also available to AI agents through our MCP server at https://afriref.dev/mcp , at the same prices.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: 'Paid endpoints may be accessed in two ways: by per-call payment over the x402 protocol'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://afriref.dev/llms.txt
    x-probed: https://afriref.dev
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
name: afriref
provenance_date: '2026-11-09'
provider_name: afriref
provider_slug: afriref-dev
slug: afriref-dev-ai-preferences
source_date: '2026-11-09'
source_filename: afriref-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://afriref.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: afriref\naid: afriref-dev\nurl: https://afriref.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: The same paid tools are also available to AI agents through our MCP server at https://afriref.dev/mcp ,\n    at the same prices.\nagent_purchases:\n  stance: allowed\n  text: 'Paid endpoints may be accessed in two ways: by per-call payment over the x402 protocol'\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://afriref.dev/llms.txt\n  x-probed: https://afriref.dev\n"
source_yaml_url: https://artifacts.apis.io/afriref-dev/ai-preferences/afriref-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from afriref's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Government
- Africa
- Reference
---
