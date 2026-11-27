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
    llms_txt_url: null
    x-probed: https://siteaware.com
  train_ai:
    stance: allowed
    text: Consultant may use the footage taken on the construction site for machine-learning and may retain, use and transfer aggregate data that does not identify Customer for any purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SiteAware
provenance_date: '2026-11-10'
provider_name: SiteAware
provider_slug: siteaware
slug: siteaware-ai-preferences
source_date: '2026-11-10'
source_filename: siteaware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://siteaware.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SiteAware\naid: siteaware\nurl: https://siteaware.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Consultant may use the footage taken on the construction site for machine-learning and may retain, use and\n    transfer aggregate data that does not identify Customer for any purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://siteaware.com\n"
source_yaml_url: https://artifacts.apis.io/siteaware/ai-preferences/siteaware-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from SiteAware's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Construction
- Construction Technology
- Quality Assurance
- Quality Management
- Artificial Intelligence
- Computer Vision
- Digital Construction Verification
- Buildings
---
