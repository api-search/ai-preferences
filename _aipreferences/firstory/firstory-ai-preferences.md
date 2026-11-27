---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Malicious registration of accounts (frequent, massive registration, etc.).
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 2.1 You grant Firstory a worldwide, non-exclusive, royalty-free license to reproduce, store, transmit, analyze, and adapt your content and its metadata, and to process it using AI Technologies, for the purpose of Service Use .
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://firstory.me/llms.txt
    x-probed: https://firstory.me
  train_ai:
    stance: conditional
    text: so that Firstory may sublicense those Public Episodes to third parties for AI Technologies purposes.
  train_genai:
    stance: conditional
    text: For the Public Episodes you publish during your use of the Free Plan, you grant Firstory a transferable and sublicensable (including through multiple tiers of sublicensing) right
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Firstory
provenance_date: '2026-11-09'
provider_name: Firstory
provider_slug: firstory
slug: firstory-ai-preferences
source_date: '2026-11-09'
source_filename: firstory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://firstory.me/en/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Firstory\naid: firstory\nurl: https://firstory.me/en/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: so that Firstory may sublicense those Public Episodes to third parties for AI Technologies purposes.\ntrain_genai:\n  stance: conditional\n  text: For the Public Episodes you publish during your use of the Free Plan, you grant Firstory a transferable\n    and sublicensable (including through multiple tiers of sublicensing) right\nai_use:\n  stance: allowed\n  text: 2.1 You grant Firstory a worldwide, non-exclusive, royalty-free license to reproduce, store, transmit, analyze,\n\
  \    and adapt your content and its metadata, and to process it using AI Technologies, for the purpose of Service\n    Use .\nagent_onboarding:\n  stance: prohibited\n  text: Malicious registration of accounts (frequent, massive registration, etc.).\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://firstory.me/llms.txt\n  x-probed: https://firstory.me\n"
source_yaml_url: https://artifacts.apis.io/firstory/ai-preferences/firstory-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
summary_line: 4 quoted statements, read from Firstory's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Podcasts
- Podcast Hosting
- Media
- Audio
- Monetization
- Analytics
- Creator Tools
- Asia Pacific
---
