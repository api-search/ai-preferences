---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any web pages contained in the Website
  agent_onboarding:
    stance: prohibited
    text: you agree not to register or subscribe for more than one account, create an account on behalf of someone else, or create a false or misleading identity on this Website or the Services.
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
    llms_txt_url: https://www.sunnyside.co/llms.txt
    x-probed: https://www.sunnyside.co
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
name: Sunnyside
provenance_date: '2026-11-10'
provider_name: Sunnyside
provider_slug: sunnyside
slug: sunnyside-ai-preferences
source_date: '2026-11-10'
source_filename: sunnyside-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sunnyside.co/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sunnyside\naid: sunnyside\nurl: https://www.sunnyside.co/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: you agree not to register or subscribe for more than one account, create an account on behalf of someone\n    else, or create a false or misleading identity on this Website or the Services.\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n\
  \    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data\n    from any web pages contained in the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sunnyside.co/llms.txt\n  x-probed: https://www.sunnyside.co\n"
source_yaml_url: https://artifacts.apis.io/sunnyside/ai-preferences/sunnyside-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Sunnyside's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Health
- Health and Wellness
- Telehealth
- Behavior Change
- Alcohol Moderation
- Consumer App
---
