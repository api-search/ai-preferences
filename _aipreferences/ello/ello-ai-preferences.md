---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application or other manual or automated program or device to retrieve, index, scrape, data mine or otherwise gather Content from the Services.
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
    x-probed: https://www.ello.com
  train_ai:
    stance: conditional
    text: We use Child Session Content to develop, train and improve our models only where you have given separate consent, which you may withdraw at any time.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ello
provenance_date: '2026-11-09'
provider_name: Ello
provider_slug: ello
slug: ello-ai-preferences
source_date: '2026-11-09'
source_filename: ello-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ello.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ello\naid: ello\nurl: https://www.ello.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We use Child Session Content to develop, train and improve our models only where you have given separate\n    consent, which you may withdraw at any time.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application or other manual or automated program or device\n    to retrieve, index, scrape,\
  \ data mine or otherwise gather Content from the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ello.com\n"
source_yaml_url: https://artifacts.apis.io/ello/ai-preferences/ello-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ello's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Education
- EdTech
- Reading
- Literacy
- Speech Recognition
- Children
- Consumer
---
