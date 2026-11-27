---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: or creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://useorigin.com/llms.txt
    x-probed: https://useorigin.com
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
name: Origin Financial
provenance_date: '2026-11-10'
provider_name: Origin Financial
provider_slug: useorigin
slug: useorigin-ai-preferences
source_date: '2026-11-10'
source_filename: useorigin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://useorigin.com/legal/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Origin Financial\naid: useorigin\nurl: https://useorigin.com/legal/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: or creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\n\
  agent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://useorigin.com/llms.txt\n  x-probed: https://useorigin.com\n"
source_yaml_url: https://artifacts.apis.io/useorigin/ai-preferences/useorigin-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Origin Financial's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Personal Finance
- Financial Planning
- AI Advisor
- Investing
- Employee Benefits
---
