---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions these tools take on the User’s instructions, or under settings the User configured, are taken on the User’s behalf and with the User’s authority
  agent_onboarding:
    stance: conditional
    text: when connecting an AI client or agent through MCP, by approving the consent screen that refers to these Terms
  agent_purchases:
    stance: conditional
    text: and purchases or spending of Credits
  ai_use:
    stance: allowed
    text: ApiWay provides the technology that sends AI Inputs to AI Third-Party Providers and returns AI Output to the User.
  signals:
    ai_txt_url: https://apiway.ai/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://apiway.ai/llms.txt
    x-probed: https://apiway.ai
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
name: Apiway
provenance_date: '2026-11-09'
provider_name: Apiway
provider_slug: apiway
slug: apiway-ai-preferences
source_date: '2026-11-09'
source_filename: apiway-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apiway.ai/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apiway\naid: apiway\nurl: https://apiway.ai/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: ApiWay provides the technology that sends AI Inputs to AI Third-Party Providers and returns AI Output to\n    the User.\nagent_onboarding:\n  stance: conditional\n  text: when connecting an AI client or agent through MCP, by approving the consent screen that refers to these\n    Terms\nagent_actions:\n  stance: conditional\n  text: Actions these tools take on the User’s instructions,\
  \ or under settings the User configured, are taken on\n    the User’s behalf and with the User’s authority\nagent_purchases:\n  stance: conditional\n  text: and purchases or spending of Credits\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://apiway.ai/ai.txt\n  llms_txt_url: https://apiway.ai/llms.txt\n  x-probed: https://apiway.ai\n"
source_yaml_url: https://artifacts.apis.io/apiway/ai-preferences/apiway-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Apiway's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Workspace
- Automation
- No-Code
---
