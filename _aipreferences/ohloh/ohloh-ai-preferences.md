---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means, including without limitation such software as robots, spiders, search retrieval applications, or other mechanisms to collect or scrape the Sites in any way, except through the use of the API Feature as governed by this API Agreement
  agent_onboarding:
    stance: prohibited
    text: Register multiple accounts for the purpose of obtaining additional API keys or increasing your aggregate API request limit.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.openhub.net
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
name: Ohloh
provenance_date: '2026-11-10'
provider_name: Ohloh
provider_slug: ohloh
slug: ohloh-ai-preferences
source_date: '2026-11-10'
source_filename: ohloh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://community.blackduck.com/s/article/Black-Duck-Open-Hub-API-Use-Agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ohloh\naid: ohloh\nurl: https://community.blackduck.com/s/article/Black-Duck-Open-Hub-API-Use-Agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Register multiple accounts for the purpose of obtaining additional API keys or increasing your aggregate\n    API request limit.\nagent_actions:\n  stance: prohibited\n  text: Use any automated means, including without limitation such software as robots, spiders, search retrieval\n    applications,\
  \ or other mechanisms to collect or scrape the Sites in any way, except through the use of the API\n    Feature as governed by this API Agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.openhub.net\n"
source_yaml_url: https://artifacts.apis.io/ohloh/ai-preferences/ohloh-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Ohloh's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Open Source
- Open Source Directory
- Code Analytics
- Software Composition
- DEVELOPER DATA
- Project
- Contributors
- Black Duck
---
