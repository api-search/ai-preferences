---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.arzana.com/llms.txt
    x-probed: https://www.arzana.com
  train_ai:
    stance: prohibited
    text: We never use your Customer Data to train, tune, or inform a model or output for any other customer, we never pool it with other customers’ data, and we never use it to train a public model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arzana
provenance_date: '2026-11-09'
provider_name: Arzana
provider_slug: arzana
slug: arzana-ai-preferences
source_date: '2026-11-09'
source_filename: arzana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arzana.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arzana\naid: arzana\nurl: https://www.arzana.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never use your Customer Data to train, tune, or inform a model or output for any other customer, we never\n    pool it with other customers’ data, and we never use it to train a public model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.arzana.com/llms.txt\n  x-probed: https://www.arzana.com\n"
source_yaml_url: https://artifacts.apis.io/arzana/ai-preferences/arzana-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Arzana's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Manufacturing
- ERP
- AI Agents
- Automation
- CRM
- Office Automation
- Distribution
- Y Combinator
---
