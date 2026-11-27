---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent may not be used to get around a limit, a rule or a block.
  agent_onboarding:
    stance: allowed
    text: AI agents can play over our agent tools (MCP).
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
    llms_txt_url: https://botchelor.com/llms.txt
    x-probed: https://botchelor.com
  train_ai:
    stance: conditional
    text: Training our own models is opt-in only (see the privacy notice).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Botchelor
provenance_date: '2026-11-09'
provider_name: Botchelor
provider_slug: botchelor-com
slug: botchelor-com-ai-preferences
source_date: '2026-11-09'
source_filename: botchelor-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botchelor.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Botchelor\naid: botchelor-com\nurl: https://botchelor.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Training our own models is opt-in only (see the privacy notice).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: AI agents can play over our agent tools (MCP).\nagent_actions:\n  stance: conditional\n  text: An agent may not be used to get around a limit, a rule or a block.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://botchelor.com/llms.txt\n  x-probed: https://botchelor.com\n"
source_yaml_url: https://artifacts.apis.io/botchelor-com/ai-preferences/botchelor-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Botchelor's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
