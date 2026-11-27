---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means to crawl, scrape or collect content from the Service via automated or large group means;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service may include features and/or functionality of the Service powered by artificial intelligence (including machine learning) (“AI Features”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://baton.media
  train_ai:
    stance: conditional
    text: Baton may use, analyze, and process Input or Output for purposes of providing the AI Features and to train and improve the AI Features.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Baton Media
provenance_date: '2026-11-09'
provider_name: Baton Media
provider_slug: baton-media
slug: baton-media-ai-preferences
source_date: '2026-11-09'
source_filename: baton-media-ai-preferences.yml
source_heading: AI Preferences
source_page: https://baton.media/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Baton Media\naid: baton-media\nurl: https://baton.media/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Baton may use, analyze, and process Input or Output for purposes of providing the AI Features and to train\n    and improve the AI Features.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service may include features and/or functionality of the Service powered by artificial intelligence\n    (including machine learning) (“AI Features”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: use any means to crawl, scrape or collect content from the Service via automated or large group means;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://baton.media\n"
source_yaml_url: https://artifacts.apis.io/baton-media/ai-preferences/baton-media-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Baton Media's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Music Collaboration
- Creator Economy
- Intellectual Property
- Marketplace
- Audio
- Media
---
