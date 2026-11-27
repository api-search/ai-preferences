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
    llms_txt_url: https://mouseflow.com/llms.txt
    x-probed: https://mouseflow.com
  train_ai:
    stance: prohibited
    text: Customer Data is never used to train any third-party AI models and is never shared across Mouseflow Customers or Accounts.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mouseflow
provenance_date: '2026-11-10'
provider_name: Mouseflow
provider_slug: mouseflow
slug: mouseflow-ai-preferences
source_date: '2026-11-10'
source_filename: mouseflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mouseflow.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mouseflow\naid: mouseflow\nurl: https://mouseflow.com/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer Data is never used to train any third-party AI models and is never shared across Mouseflow Customers\n    or Accounts.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mouseflow.com/llms.txt\n\
  \  x-probed: https://mouseflow.com\n"
source_yaml_url: https://artifacts.apis.io/mouseflow/ai-preferences/mouseflow-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Mouseflow's own page on 2026-11-10.
synthetic: false
tags:
- Company
---
