---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Service by any means other than publicly supported interfaces (for example, “scraping’)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: you agree that we may process your Content with AI if you use these certain services to provide, maintain, develop, and improve our Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.valence.co
  train_ai:
    stance: prohibited
    text: We do not use your data to train our model or any underlying models.
  train_genai:
    stance: prohibited
    text: We do not use your data to train our model or any underlying models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Valence (FKA Shift)
provenance_date: '2026-11-10'
provider_name: Valence (FKA Shift)
provider_slug: valence-fka-shift
slug: valence-fka-shift-ai-preferences
source_date: '2026-11-10'
source_filename: valence-fka-shift-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.valence.co/other/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Valence (FKA Shift)\naid: valence-fka-shift\nurl: https://www.valence.co/other/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train our model or any underlying models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your data to train our model or any underlying models.\nai_use:\n  stance: allowed\n  text: you agree that we may process your Content with AI if you use these certain services to provide, maintain,\n    develop, and improve our Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: access or search the Service by any means other than publicly supported interfaces (for example, “scraping’)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.valence.co\n"
source_yaml_url: https://artifacts.apis.io/valence-fka-shift/ai-preferences/valence-fka-shift-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Valence (FKA Shift)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Coaching
- Leadership Development
- Human Resources
- Teamwork
- Enterprise
---
