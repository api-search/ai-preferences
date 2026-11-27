---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to scrape Our content for any purpose.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Peppy may use AI Technology to support the delivery of content, navigation of resources, and generation of insights within the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://peppy.health
  train_ai:
    stance: conditional
    text: Your acceptance or rejection of suggestions may help train Our suggestion engine
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Peppy
provenance_date: '2026-11-10'
provider_name: Peppy
provider_slug: peppy
slug: peppy-ai-preferences
source_date: '2026-11-10'
source_filename: peppy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://peppy.health/end-user-licence-agreement-2026
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Peppy\naid: peppy\nurl: https://peppy.health/end-user-licence-agreement-2026\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your acceptance or rejection of suggestions may help train Our suggestion engine\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Peppy may use AI Technology to support the delivery of content, navigation of resources, and generation\n    of insights within the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to scrape Our content for any purpose.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://peppy.health\n"
source_yaml_url: https://artifacts.apis.io/peppy/ai-preferences/peppy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Peppy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Employee Benefits
- Digital Health
- Women's Health
- Menopause
- Fertility
- Neurodiversity
- Wellbeing
---
