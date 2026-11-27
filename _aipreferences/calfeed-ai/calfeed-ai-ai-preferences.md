---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, abuse, or attempt to reverse-engineer the Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By submitting it, you grant Calfeed a non-exclusive license to process, store, transmit, and display the content as needed to provide the Service (including AI processing through third-party providers and serving public calendar URLs you publish).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://calfeed.ai/llms.txt
    x-probed: https://calfeed.ai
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
name: Calfeed
provenance_date: '2026-11-09'
provider_name: Calfeed
provider_slug: calfeed-ai
slug: calfeed-ai-ai-preferences
source_date: '2026-11-09'
source_filename: calfeed-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calfeed.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calfeed\naid: calfeed-ai\nurl: https://calfeed.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By submitting it, you grant Calfeed a non-exclusive license to process, store, transmit, and display the\n    content as needed to provide the Service (including AI processing through third-party providers and serving\n    public calendar URLs you publish).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, abuse, or attempt to reverse-engineer\
  \ the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://calfeed.ai/llms.txt\n  x-probed: https://calfeed.ai\n"
source_yaml_url: https://artifacts.apis.io/calfeed-ai/ai-preferences/calfeed-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Calfeed's own page on 2026-11-09.
synthetic: false
tags:
- Calendar
- Productivity
- Scheduling
- Web App
---
