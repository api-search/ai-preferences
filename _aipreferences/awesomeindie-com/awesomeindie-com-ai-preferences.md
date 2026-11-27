---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or hammer us. No bulk automated collection of pages, profiles or the API, no attempt to get round rate limits or authentication, no security testing without asking first.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 'Everything submitted is checked automatically first: a model reads the submission and the page it links to.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://awesomeindie.com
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
name: Awesome Indie
provenance_date: '2026-11-09'
provider_name: Awesome Indie
provider_slug: awesomeindie-com
slug: awesomeindie-com-ai-preferences
source_date: '2026-11-09'
source_filename: awesomeindie-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awesomeindie.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Awesome Indie\naid: awesomeindie-com\nurl: https://awesomeindie.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 'Everything submitted is checked automatically first: a model reads the submission and the page it links\n    to.'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape or hammer us. No bulk automated collection of pages, profiles or the API, no attempt to get round\n    rate limits or authentication, no security testing\
  \ without asking first.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://awesomeindie.com\n"
source_yaml_url: https://artifacts.apis.io/awesomeindie-com/ai-preferences/awesomeindie-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Awesome Indie's own page on 2026-11-09.
synthetic: false
tags:
- Indie
- Launchpad
- Marketplace
- Tech
- Community
- Product
---
