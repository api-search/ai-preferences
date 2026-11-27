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
    text: the Services utilise probabilistic artificial intelligence and machine learning technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://conduct.ai
  train_ai:
    stance: prohibited
    text: Conduct AI shall never use Customer Data (including Customer's specific SAP custom code or business logic) for such purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Conduct AI
provenance_date: '2026-11-09'
provider_name: Conduct AI
provider_slug: conduct-ai
slug: conduct-ai-ai-preferences
source_date: '2026-11-09'
source_filename: conduct-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://conduct.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Conduct AI\naid: conduct-ai\nurl: https://conduct.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Conduct AI shall never use Customer Data (including Customer's specific SAP custom code or business logic)\n    for such purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Services utilise probabilistic artificial intelligence and machine learning technologies\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://conduct.ai\n"
source_yaml_url: https://artifacts.apis.io/conduct-ai/ai-preferences/conduct-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Conduct AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Enterprise Software
- SAP
- S/4HANA
- Legacy Modernization
- Code Analysis
- IT Operations
---
