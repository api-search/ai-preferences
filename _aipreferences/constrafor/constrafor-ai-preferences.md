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
    text: Customer acknowledges that Cru Accounting uses automated agents and artificial-intelligence models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.constrafor.com
  train_ai:
    stance: conditional
    text: in order to operate, develop, train, evaluate, and improve their respective products, services, models, and algorithms, including machine-learning and artificial-intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Constrafor
provenance_date: '2026-11-09'
provider_name: Constrafor
provider_slug: constrafor
slug: constrafor-ai-preferences
source_date: '2026-11-09'
source_filename: constrafor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.constrafor.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Constrafor\naid: constrafor\nurl: https://www.constrafor.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: in order to operate, develop, train, evaluate, and improve their respective products, services, models,\n    and algorithms, including machine-learning and artificial-intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer acknowledges that Cru Accounting uses automated agents and artificial-intelligence models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.constrafor.com\n"
source_yaml_url: https://artifacts.apis.io/constrafor/ai-preferences/constrafor-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Constrafor's own page on 2026-11-09.
synthetic: false
tags:
- Construction
- Fintech
- Software-as-a-Service
- Payments
- Risk Management
- Company
---
