---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using bots, crawlers, scrapers, or automated tools to access, collect, or extract data from the Platform without express written authorization from Antix Interactive.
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
    llms_txt_url: https://aige.ws/llms.txt
    x-probed: https://aige.ws
  train_ai:
    stance: prohibited
    text: We do not use your prompts, uploads or AI Outputs to train or fine-tune AI models.
  train_genai:
    stance: prohibited
    text: We do not use your prompts, uploads or AI Outputs to train or fine-tune AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AIGE
provenance_date: '2026-11-09'
provider_name: AIGE
provider_slug: aige-ws
slug: aige-ws-ai-preferences
source_date: '2026-11-09'
source_filename: aige-ws-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aige.ws/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIGE\naid: aige-ws\nurl: https://aige.ws/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your prompts, uploads or AI Outputs to train or fine-tune AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your prompts, uploads or AI Outputs to train or fine-tune AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using bots, crawlers, scrapers, or automated tools to access, collect, or extract data from the Platform\n    without express written authorization\
  \ from Antix Interactive.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aige.ws/llms.txt\n  x-probed: https://aige.ws\n"
source_yaml_url: https://artifacts.apis.io/aige-ws/ai-preferences/aige-ws-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from AIGE's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Branding
- Platform
---
