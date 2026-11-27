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
    stance: conditional
    text: All AI/ML inference performed in connection with the Single Tenant Hosting Services is executed within the Dedicated Environment, using models hosted on infrastructure dedicated to Customer.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.neo.tax/llms.txt
    x-probed: https://neo.tax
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
name: Neo.Tax
provenance_date: '2026-11-10'
provider_name: Neo.Tax
provider_slug: neotax
slug: neotax-ai-preferences
source_date: '2026-11-10'
source_filename: neotax-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.neo.tax/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Neo.Tax\naid: neotax\nurl: https://www.neo.tax/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: All AI/ML inference performed in connection with the Single Tenant Hosting Services is executed within the\n    Dedicated Environment, using models hosted on infrastructure dedicated to Customer.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.neo.tax/llms.txt\n  x-probed: https://neo.tax\n"
source_yaml_url: https://artifacts.apis.io/neotax/ai-preferences/neotax-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Neo.Tax's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Tax
- R&D Tax Credit
- Accounting
- Fintech
- Compliance
- Artificial Intelligence
- Automation
---
