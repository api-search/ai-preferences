---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any means of systematic retrieval of data or content on our Site, or any manual or automated process (e.g., bots, scrapers, spiders) to retrieve, index, scrape, data mine, or otherwise gather content of the Site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may interact with any artificial intelligence or automated chatbot features made available through the Site ("AI Features") solely for their intended purpose and in compliance with these Terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.allstate.com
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
name: Allstate
provenance_date: '2026-11-09'
provider_name: Allstate
provider_slug: allstate
slug: allstate-ai-preferences
source_date: '2026-11-09'
source_filename: allstate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.allstate.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Allstate\naid: allstate\nurl: https://www.allstate.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may interact with any artificial intelligence or automated chatbot features made available through the\n    Site (\"AI Features\") solely for their intended purpose and in compliance with these Terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any means of systematic retrieval of data or content on our Site, or any manual or\
  \ automated process\n    (e.g., bots, scrapers, spiders) to retrieve, index, scrape, data mine, or otherwise gather content of the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.allstate.com\n"
source_yaml_url: https://artifacts.apis.io/allstate/ai-preferences/allstate-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Allstate's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Auto Insurance
- Home Insurance
- Life Insurance
- Personal Lines
- Property and Casualty
---
