---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (3) use automated scripts to collect information from or otherwise interact with the Site or Technology;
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
    x-probed: https://www.concertai.com
  train_ai:
    stance: prohibited
    text: (4) alter, modify, reproduce, create derivative works of the Site, Materials, or Technology;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ConcertAI
provenance_date: '2026-11-09'
provider_name: ConcertAI
provider_slug: concertai
slug: concertai-ai-preferences
source_date: '2026-11-09'
source_filename: concertai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.concertai.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ConcertAI\naid: concertai\nurl: https://www.concertai.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (4) alter, modify, reproduce, create derivative works of the Site, Materials, or Technology;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (3) use automated scripts to collect information from or otherwise interact with the Site or Technology;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.concertai.com\n"
source_yaml_url: https://artifacts.apis.io/concertai/ai-preferences/concertai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ConcertAI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Oncology
- Artificial Intelligence
- Real-World Data
- Clinical Trials
- Life Sciences
- Medical Imaging
- Health Data
---
