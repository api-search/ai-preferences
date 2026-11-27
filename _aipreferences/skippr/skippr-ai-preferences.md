---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use the Agent to contact or interact with individuals who have not been given adequate notice and, where required, have not given consent.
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
    llms_txt_url: null
    x-probed: https://skippr.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content, Session Data, or Workspace Data for advertising or for training general-purpose models.
  train_genai:
    stance: prohibited
    text: We do not use Customer Content, Session Data, or Workspace Data for advertising or for training general-purpose models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Skippr
provenance_date: '2026-11-10'
provider_name: Skippr
provider_slug: skippr
slug: skippr-ai-preferences
source_date: '2026-11-10'
source_filename: skippr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.skippr.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skippr\naid: skippr\nurl: https://www.skippr.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content, Session Data, or Workspace Data for advertising or for training general-purpose\n    models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Content, Session Data, or Workspace Data for advertising or for training general-purpose\n    models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use the Agent to contact or interact with individuals\
  \ who have not been given adequate notice and, where\n    required, have not given consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://skippr.ai\n"
source_yaml_url: https://artifacts.apis.io/skippr/ai-preferences/skippr-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Skippr's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Voice Agents
- Developer Tools
- MCP
- SDK
- Product Analytics
- Accessibility
---
