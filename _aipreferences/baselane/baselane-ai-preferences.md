---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Services may utilize or integrate artificial intelligence and deep learning platforms, algorithms, tools and models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://baselane.com
  train_ai:
    stance: allowed
    text: your Input may be used by Baselane or third-party providers of the AI Services to train and improve the AI Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Baselane
provenance_date: '2026-11-09'
provider_name: Baselane
provider_slug: baselane
slug: baselane-ai-preferences
source_date: '2026-11-09'
source_filename: baselane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.baselane.com/legal/general-agreements/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Baselane\naid: baselane\nurl: https://www.baselane.com/legal/general-agreements/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: your Input may be used by Baselane or third-party providers of the AI Services to train and improve the\n    AI Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Services may utilize or integrate artificial intelligence and deep learning platforms, algorithms, tools\n    and models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you\
  \ shall not use any manual or automated software, devices or other processes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://baselane.com\n"
source_yaml_url: https://artifacts.apis.io/baselane/ai-preferences/baselane-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Baselane's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- PropTech
- Landlord Banking
- Rent Collection
- Real Estate
- Banking
- Bookkeeping
---
