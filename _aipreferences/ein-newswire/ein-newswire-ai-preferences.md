---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (xxi) except for standard search engine or Internet browser usage, use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Services or web sites
  agent_onboarding:
    stance: prohibited
    text: creating Accounts by automated means or under false pretenses;
  agent_purchases:
    stance: prohibited
    text: use a buying agent or purchasing agent to create or use a Paid Account or make any purchases from or through Our Services or web sites;
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.einpresswire.com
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
name: EIN Newswire
provenance_date: '2026-11-09'
provider_name: EIN Newswire
provider_slug: ein-newswire
slug: ein-newswire-ai-preferences
source_date: '2026-11-09'
source_filename: ein-newswire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.einpresswire.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EIN Newswire\naid: ein-newswire\nurl: https://www.einpresswire.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating Accounts by automated means or under false pretenses;\nagent_actions:\n  stance: prohibited\n  text: (xxi) except for standard search engine or Internet browser usage, use, launch, develop, or distribute any\n    automated system, including without limitation, any spider, robot, cheat utility,\
  \ scraper, or offline reader\n    that accesses the Services or web sites\nagent_purchases:\n  stance: prohibited\n  text: use a buying agent or purchasing agent to create or use a Paid Account or make any purchases from or through\n    Our Services or web sites;\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.einpresswire.com\n"
source_yaml_url: https://artifacts.apis.io/ein-newswire/ai-preferences/ein-newswire-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from EIN Newswire's own page on 2026-11-09.
synthetic: false
tags:
- Media
- News Distribution
- Press Releases
- Public Relations
- Newswire
- Content Syndication
- RSS
- Marketing
---
