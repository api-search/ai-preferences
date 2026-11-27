---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or extract data from the Service without authorization
  agent_onboarding:
    stance: prohibited
    text: You may not create accounts through automated means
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
    llms_txt_url: https://fabricate.build/llms.txt
    x-probed: https://fabricate.build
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
name: Fabricate
provenance_date: '2026-11-09'
provider_name: Fabricate
provider_slug: fabricate-build
slug: fabricate-build-ai-preferences
source_date: '2026-11-09'
source_filename: fabricate-build-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fabricate.build/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fabricate\naid: fabricate-build\nurl: https://fabricate.build/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You may not create accounts through automated means\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or extract data from the Service without authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fabricate.build/llms.txt\n\
  \  x-probed: https://fabricate.build\n"
source_yaml_url: https://artifacts.apis.io/fabricate-build/ai-preferences/fabricate-build-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Fabricate's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- No-Code
- App Builder
- Cloudflare
- Web Development
---
