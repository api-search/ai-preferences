---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the Site;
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
    llms_txt_url: null
    x-probed: https://www.bespokepost.com
  train_ai:
    stance: allowed
    text: By using these features, you understand that our vendors may process the information obtained through the feature to provide the service on our behalf; this may include training AI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: nabfly
provenance_date: '2026-11-10'
provider_name: nabfly
provider_slug: nabfly
slug: nabfly-ai-preferences
source_date: '2026-11-10'
source_filename: nabfly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bespokepost.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: nabfly\naid: nabfly\nurl: https://www.bespokepost.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: By using these features, you understand that our vendors may process the information obtained through the\n    feature to provide the service on our behalf; this may include training AI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) use manual or automated software, devices, or other processes to \"crawl\" or \"spider\" any page of the\n\
  \    Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bespokepost.com\n"
source_yaml_url: https://artifacts.apis.io/nabfly/ai-preferences/nabfly-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from nabfly's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Retail
- Subscription
- Consumer
- Direct to Consumer
- Menswear
- Lifestyle
---
