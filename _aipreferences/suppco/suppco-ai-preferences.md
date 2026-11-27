---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use any manual or automated software, devices or other processes
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Chatbot uses natural language processing and large language model technologies provided by SuppCo and its third-party service providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://supp.co/llms.txt
    x-probed: https://supp.co
  train_ai:
    stance: allowed
    text: SuppCo reserves the right to use, disclose and otherwise process such Aggregated Data to improve its products and services, including for machine learning training and development of artificial intelligence modules
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SuppCo
provenance_date: '2026-11-10'
provider_name: SuppCo
provider_slug: suppco
slug: suppco-ai-preferences
source_date: '2026-11-10'
source_filename: suppco-ai-preferences.yml
source_heading: AI Preferences
source_page: https://supp.co/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SuppCo\naid: suppco\nurl: https://supp.co/about/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: SuppCo reserves the right to use, disclose and otherwise process such Aggregated Data to improve its products\n    and services, including for machine learning training and development of artificial intelligence modules\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Chatbot uses natural language processing and large language model technologies provided by SuppCo and\n    its third-party service providers.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) use any manual or automated software, devices or other processes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://supp.co/llms.txt\n  x-probed: https://supp.co\n"
source_yaml_url: https://artifacts.apis.io/suppco/ai-preferences/suppco-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from SuppCo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Supplements
- Health
- Wellness
- Nutrition
- Consumer App
- Mobile
- Health Data
---
