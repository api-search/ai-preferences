---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, or use automated means to access the Service beyond any published API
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
    x-probed: https://usenarrative.ai
  train_ai:
    stance: conditional
    text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.
  train_genai:
    stance: conditional
    text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Usenarrative
provenance_date: '2026-11-10'
provider_name: Usenarrative
provider_slug: usenarrative-ai
slug: usenarrative-ai-ai-preferences
source_date: '2026-11-10'
source_filename: usenarrative-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usenarrative.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Usenarrative\naid: usenarrative-ai\nurl: https://usenarrative.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.\ntrain_genai:\n  stance: conditional\n  text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, or use automated means to access the Service beyond any published\
  \ API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://usenarrative.ai\n"
source_yaml_url: https://artifacts.apis.io/usenarrative-ai/ai-preferences/usenarrative-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Usenarrative's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video Editing
- Software-as-a-Service
- Creator Tools
---
