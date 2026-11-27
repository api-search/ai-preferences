---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Skrivåtkomst slår du på själv på kontosidan , efter en varning.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Allt hämtas från Fortnox när du frågar och lämnas vidare till din AI‑assistent.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://novusmcp.se/llms.txt
    x-probed: https://novusmcp.se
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
name: novusmcp-se
provenance_date: '2026-11-10'
provider_name: novusmcp-se
provider_slug: novusmcp-se
slug: novusmcp-se-ai-preferences
source_date: '2026-11-10'
source_filename: novusmcp-se-ai-preferences.yml
source_heading: AI Preferences
source_page: https://novusmcp.se/villkor
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: novusmcp-se\naid: novusmcp-se\nurl: https://novusmcp.se/villkor\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Allt hämtas från Fortnox när du frågar och lämnas vidare till din AI‑assistent.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Skrivåtkomst slår du på själv på kontosidan , efter en varning.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://novusmcp.se/llms.txt\n  x-probed: https://novusmcp.se\n"
source_yaml_url: https://artifacts.apis.io/novusmcp-se/ai-preferences/novusmcp-se-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from novusmcp-se's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Accounting
- Artificial Intelligence
- Integration
- Fortnox
- Sweden
---
