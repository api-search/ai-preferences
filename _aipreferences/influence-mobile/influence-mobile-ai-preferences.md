---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You specifically agree not to access (or attempt to access) any of the Services through any automated means (including, without limitation, use of scripts or web crawlers) and shall ensure that you comply with the instructions set out in any robots.txt file present on the Services.
  agent_onboarding:
    stance: prohibited
    text: You agree not to create an Account using a false identity or information, or on behalf of someone other than yourself.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.influencemobile.com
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
name: Influence Mobile
provenance_date: '2026-11-09'
provider_name: Influence Mobile
provider_slug: influence-mobile
slug: influence-mobile-ai-preferences
source_date: '2026-11-09'
source_filename: influence-mobile-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.influencemobile.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Influence Mobile\naid: influence-mobile\nurl: https://www.influencemobile.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You agree not to create an Account using a false identity or information, or on behalf of someone other\n    than yourself.\nagent_actions:\n  stance: prohibited\n  text: You specifically agree not to access (or attempt to access) any of the Services through any automated means\n    (including, without limitation,\
  \ use of scripts or web crawlers) and shall ensure that you comply with the instructions\n    set out in any robots.txt file present on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.influencemobile.com\n"
source_yaml_url: https://artifacts.apis.io/influence-mobile/ai-preferences/influence-mobile-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Influence Mobile's own page on 2026-11-09.
synthetic: false
tags:
- Mobile Gaming
- Advertising
- Data Platform
- Player Acquisition
- Rewarded Play
- User Acquisition
- Loyalty Rewards
---
