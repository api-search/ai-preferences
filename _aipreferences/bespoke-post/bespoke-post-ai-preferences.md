---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) run any form of auto-responder or "spam" on the Services; (v) use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: we may offer interactive customer service features, supported by AI, to assist you. When you participate in the interactive features, your interactions may be kept, including transcripts with interactive AI chat features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bespokepost.com/llms.txt
    x-probed: https://www.bespokepost.com
  train_ai:
    stance: conditional
    text: our vendors may process the information obtained through the feature to provide the service on our behalf; this may include training AI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bespoke Post
provenance_date: '2026-11-09'
provider_name: Bespoke Post
provider_slug: bespoke-post
slug: bespoke-post-ai-preferences
source_date: '2026-11-09'
source_filename: bespoke-post-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bespokepost.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bespoke Post\naid: bespoke-post\nurl: https://www.bespokepost.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: our vendors may process the information obtained through the feature to provide the service on our behalf;\n    this may include training AI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: we may offer interactive customer service features, supported by AI, to assist you. When you participate\n    in the interactive features, your interactions may be kept, including transcripts with interactive AI chat features.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) run any form of auto-responder or \"spam\" on the Services; (v) use manual or automated software, devices,\n    or other processes to \"crawl\" or \"spider\" any page of the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bespokepost.com/llms.txt\n  x-probed: https://www.bespokepost.com\n"
source_yaml_url: https://artifacts.apis.io/bespoke-post/ai-preferences/bespoke-post-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Bespoke Post's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Retail
- Subscription
- Direct to Consumer
- Consumer Goods
- Apparel
- Men's Lifestyle
---
