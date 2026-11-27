---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, access in violation of these Terms, monitor, index, frame, link, copy, or search (or attempt to do so) the Service by any means (automated or non-automated) other than through currently available, published interfaces that are provided by Piazza (and only pursuant to these Terms) (crawling the Service is permissible in accordance with these Terms, but scraping the Service without the prior written consent of Piazza is expressly prohibited)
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
    x-probed: https://www.piazza.com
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
name: Piazza
provenance_date: '2026-11-10'
provider_name: Piazza
provider_slug: piazza
slug: piazza-ai-preferences
source_date: '2026-11-10'
source_filename: piazza-ai-preferences.yml
source_heading: AI Preferences
source_page: https://piazza.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Piazza\naid: piazza\nurl: https://piazza.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, access in violation of these Terms, monitor, index, frame, link, copy, or search (or attempt to\n    do so) the Service by any means (automated or non-automated) other than through currently available, published\n    interfaces that are provided by Piazza (and only pursuant to these\
  \ Terms) (crawling the Service is permissible\n    in accordance with these Terms, but scraping the Service without the prior written consent of Piazza is expressly\n    prohibited)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.piazza.com\n"
source_yaml_url: https://artifacts.apis.io/piazza/ai-preferences/piazza-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Piazza's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Education
- EdTech
- Q&A
- Collaboration
- LMS
- Higher Education
- LTI
---
