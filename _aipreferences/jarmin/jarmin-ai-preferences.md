---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may use Customer Content to provide the Services to you, including to generate outputs, provide recommendations
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.jarmin.ai/llms.txt
    x-probed: https://jarmin.ai
  train_ai:
    stance: conditional
    text: We do not use Customer Content to train, fine-tune, or improve any foundation model, or any model or feature used to provide services to other customers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jarmin
provenance_date: '2026-11-09'
provider_name: Jarmin
provider_slug: jarmin
slug: jarmin-ai-preferences
source_date: '2026-11-09'
source_filename: jarmin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jarmin.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jarmin\naid: jarmin\nurl: https://www.jarmin.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Customer Content to train, fine-tune, or improve any foundation model, or any model or feature\n    used to provide services to other customers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may use Customer Content to provide the Services to you, including to generate outputs, provide recommendations\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.jarmin.ai/llms.txt\n  x-probed: https://jarmin.ai\n"
source_yaml_url: https://artifacts.apis.io/jarmin/ai-preferences/jarmin-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Jarmin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agentic Systems
- Machine Learning
- Automation
- AI Employees
- Y Combinator
---
