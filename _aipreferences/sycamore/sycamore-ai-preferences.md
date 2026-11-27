---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer will not (and will not permit anyone else to, including via automated means or AI agents)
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
    llms_txt_url: https://sycamore.so/llms.txt
    x-probed: https://sycamore.so
  train_ai:
    stance: allowed
    text: Sycamore may train or fine-tune any large language model or other artificial intelligence technology on Customer Data.
  train_genai:
    stance: allowed
    text: Sycamore may train or fine-tune any large language model or other artificial intelligence technology on Customer Data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sycamore
provenance_date: '2026-11-10'
provider_name: Sycamore
provider_slug: sycamore
slug: sycamore-ai-preferences
source_date: '2026-11-10'
source_filename: sycamore-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sycamore.so/policies/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sycamore\naid: sycamore\nurl: https://sycamore.so/policies/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Sycamore may train or fine-tune any large language model or other artificial intelligence technology on\n    Customer Data.\ntrain_genai:\n  stance: allowed\n  text: Sycamore may train or fine-tune any large language model or other artificial intelligence technology on\n    Customer Data.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer will not (and will not\
  \ permit anyone else to, including via automated means or AI agents)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sycamore.so/llms.txt\n  x-probed: https://sycamore.so\n"
source_yaml_url: https://artifacts.apis.io/sycamore/ai-preferences/sycamore-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Sycamore's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Operating System
- Enterprise Software
- Agent Governance
- Autonomous Agents
- Enterprise AI
---
