---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using data mining, robots, or similar tools.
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
    llms_txt_url: https://ardentech.ai/llms.txt
    x-probed: https://ardentech.ai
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
name: Arden
provenance_date: '2026-11-09'
provider_name: Arden
provider_slug: arden
slug: arden-ai-preferences
source_date: '2026-11-09'
source_filename: arden-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ardentech.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arden\naid: arden\nurl: https://ardentech.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    data mining, robots, or similar tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://ardentech.ai/llms.txt\n  x-probed: https://ardentech.ai\n"
source_yaml_url: https://artifacts.apis.io/arden/ai-preferences/arden-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arden's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Internal Audit
- SOX Compliance
- Audit Automation
- GRC
- Artificial Intelligence
- AI Agents
- Financial Reporting
- Y Combinator
---
