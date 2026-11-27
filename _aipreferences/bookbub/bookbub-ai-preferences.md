---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Sites, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Sites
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.bookbub.com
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
name: Bookbub
provenance_date: '2026-11-09'
provider_name: Bookbub
provider_slug: bookbub
slug: bookbub-ai-preferences
source_date: '2026-11-09'
source_filename: bookbub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bookbub.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bookbub\naid: bookbub\nurl: https://www.bookbub.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Sites, or to generate automated\n    searches, requests, or queries to (or to strip, scrape, or mine data from) the Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals:\
  \ null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bookbub.com\n"
source_yaml_url: https://artifacts.apis.io/bookbub/ai-preferences/bookbub-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bookbub's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Books
- Publishing
- Ebooks
- Reading
- Book Discovery
- Author Marketing
- Advertising
- Media
- Consumer
---
