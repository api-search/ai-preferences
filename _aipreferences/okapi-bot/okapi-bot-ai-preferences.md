---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Any automated use of the data, such as checking code or dependencies against it, goes through Okapi's check API.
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
    llms_txt_url: https://www.okapi.bot/llms.txt
    x-probed: https://www.okapi.bot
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
name: Okapi
provenance_date: '2026-11-10'
provider_name: Okapi
provider_slug: okapi-bot
slug: okapi-bot-ai-preferences
source_date: '2026-11-10'
source_filename: okapi-bot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.okapi.bot/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Okapi\naid: okapi-bot\nurl: https://www.okapi.bot/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Any automated use of the data, such as checking code or dependencies against it, goes through Okapi's check\n    API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.okapi.bot/llms.txt\n\
  \  x-probed: https://www.okapi.bot\n"
source_yaml_url: https://artifacts.apis.io/okapi-bot/ai-preferences/okapi-bot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Okapi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- API Change Management
- Breaking Changes
- Deprecation
- GitHub App
- Developer Tools
- API Monitoring
- AI Agents
---
