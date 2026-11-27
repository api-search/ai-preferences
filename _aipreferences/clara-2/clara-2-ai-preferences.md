---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, “scrape,” “crawl,” or “spider” any pages that are part of the Services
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
    x-probed: https://askclara.com
  train_ai:
    stance: allowed
    text: including to train the Models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clara 2
provenance_date: '2026-11-09'
provider_name: Clara 2
provider_slug: clara-2
slug: clara-2-ai-preferences
source_date: '2026-11-09'
source_filename: clara-2-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askclara.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clara 2\naid: clara-2\nurl: https://askclara.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: including to train the Models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to access, “scrape,” “crawl,” or “spider” any pages that\n    are part of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://askclara.com\n"
source_yaml_url: https://artifacts.apis.io/clara-2/ai-preferences/clara-2-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Clara 2's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Primary Care
- Telehealth
- Artificial Intelligence
- Longevity
- Digital Health
- HIPAA
- Y Combinator
---
