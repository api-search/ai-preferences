---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation "robots," "spiders," "offline readers," etc., to access the Service in a manner that sends more request messages to the ActivityHero servers than a human can reasonably produce in the same period of time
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
    x-probed: https://activityhero.com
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
name: ActivityHero
provenance_date: '2026-11-09'
provider_name: ActivityHero
provider_slug: activityhero
slug: activityhero-ai-preferences
source_date: '2026-11-09'
source_filename: activityhero-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.activityhero.com/pages/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ActivityHero\naid: activityhero\nurl: https://www.activityhero.com/pages/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation \"robots,\" \"spiders,\" \"offline readers,\" etc., to\n    access the Service in a manner that sends more request messages to the ActivityHero servers than a human can\n    reasonably produce in the same period of\
  \ time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://activityhero.com\n"
source_yaml_url: https://artifacts.apis.io/activityhero/ai-preferences/activityhero-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ActivityHero's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Kids Activities
- Camps
- Classes
- Marketplace
- Registration
- Webhook
- Education
---
