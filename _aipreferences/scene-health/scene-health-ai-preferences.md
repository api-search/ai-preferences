---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) cause or launch any programs or scripts for the purpose of scraping, indexing, surveying, or otherwise data mining any portion of the Service
  agent_onboarding:
    stance: prohibited
    text: You agree not to create an Account using a false identity or information or on behalf of someone other than yourself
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
    llms_txt_url: https://www.scene.health/llms.txt
    x-probed: https://www.scene.health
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
name: Scene Health
provenance_date: '2026-11-10'
provider_name: Scene Health
provider_slug: scene-health
slug: scene-health-ai-preferences
source_date: '2026-11-10'
source_filename: scene-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.scene.health/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scene Health\naid: scene-health\nurl: https://www.scene.health/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You agree not to create an Account using a false identity or information or on behalf of someone other than\n    yourself\nagent_actions:\n  stance: prohibited\n  text: (v) cause or launch any programs or scripts for the purpose of scraping, indexing, surveying, or otherwise\n    data mining any portion\
  \ of the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.scene.health/llms.txt\n  x-probed: https://www.scene.health\n"
source_yaml_url: https://artifacts.apis.io/scene-health/ai-preferences/scene-health-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Scene Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Digital Health
- Medication Adherence
- Patient Engagement
- Telehealth
- Medicaid
- Public Health
- Clinical Trials
---
