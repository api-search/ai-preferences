---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using any automated system, including without limitation robots, spiders, offline readers, etc., to access the Site in a manner that sends more request messages to Dandy servers than a human can reasonably produce in the same period of time by using a conventional on-line web browser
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
    llms_txt_url: https://www.meetdandy.com/llms.txt
    x-probed: https://www.meetdandy.com
  train_ai:
    stance: prohibited
    text: Any automated analytical technique aimed at analyzing text and data in digital form to generate information or develop, train, fine-tune or validate AI systems or models which includes but is not limited to patterns, trends and correlations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dandy
provenance_date: '2026-11-09'
provider_name: Dandy
provider_slug: dandy
slug: dandy-ai-preferences
source_date: '2026-11-09'
source_filename: dandy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.meetdandy.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dandy\naid: dandy\nurl: https://www.meetdandy.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Any automated analytical technique aimed at analyzing text and data in digital form to generate information\n    or develop, train, fine-tune or validate AI systems or models which includes but is not limited to patterns,\n    trends and correlations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using any automated\
  \ system, including without limitation robots, spiders, offline readers, etc., to access\n    the Site in a manner that sends more request messages to Dandy servers than a human can reasonably produce in\n    the same period of time by using a conventional on-line web browser\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.meetdandy.com/llms.txt\n  x-probed: https://www.meetdandy.com\n"
source_yaml_url: https://artifacts.apis.io/dandy/ai-preferences/dandy-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Dandy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Dental
- Digital Dentistry
- Dental Lab
- Healthcare
- Health Tech
- Intraoral Scanners
- Orthodontics
- Manufacturing
- DSO
---
