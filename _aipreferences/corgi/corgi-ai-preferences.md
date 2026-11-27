---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    llms_txt_url: https://www.corgi.insure/llms.txt
    x-probed: https://corgi.insure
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
name: Corgi
provenance_date: '2026-11-09'
provider_name: Corgi
provider_slug: corgi
slug: corgi-ai-preferences
source_date: '2026-11-09'
source_filename: corgi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corgi.insure/docs/Corgi%20Terms%20of%20Service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Corgi\naid: corgi\nurl: https://corgi.insure/docs/Corgi%20Terms%20of%20Service.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.corgi.insure/llms.txt\n  x-probed: https://corgi.insure\n"
source_yaml_url: https://artifacts.apis.io/corgi/ai-preferences/corgi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Corgi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Business Insurance
- Startups
- Cyber Insurance
- Artificial Intelligence
- Financial Services
---
