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
    llms_txt_url: https://rescale.com/llms.txt
    x-probed: https://rescale.com
  train_ai:
    stance: conditional
    text: Rescale may collect Usage Data and use it to operate, improve, train, and support the Rescale Platform
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rescale
provenance_date: '2026-11-10'
provider_name: Rescale
provider_slug: rescale
slug: rescale-ai-preferences
source_date: '2026-11-10'
source_filename: rescale-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rescale.com/company/legal/customer-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rescale\naid: rescale\nurl: https://rescale.com/company/legal/customer-agreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Rescale may collect Usage Data and use it to operate, improve, train, and support the Rescale Platform\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rescale.com/llms.txt\n\
  \  x-probed: https://rescale.com\n"
source_yaml_url: https://artifacts.apis.io/rescale/ai-preferences/rescale-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Rescale's own page on 2026-11-10.
synthetic: false
tags:
- Company
- High Performance Computing
- Simulation
- Cloud
- Engineering
- CAE
- HPC
- AI Physics
- Job
- Compute
---
