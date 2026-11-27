---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Service by automated means other than our API, SDKs and MCP server, or scrape, crawl or copy the Service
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
    x-probed: https://etchv.com
  train_ai:
    stance: prohibited
    text: We don’t use Your Content to train or improve machine learning models, and we don’t sell it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: etchv
provenance_date: '2026-11-09'
provider_name: etchv
provider_slug: etchv
slug: etchv-ai-preferences
source_date: '2026-11-09'
source_filename: etchv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://etchv.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: etchv\naid: etchv\nurl: https://etchv.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t use Your Content to train or improve machine learning models, and we don’t sell it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Service by automated means other than our API, SDKs and MCP server, or scrape, crawl or copy\n    the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://etchv.com\n"
source_yaml_url: https://artifacts.apis.io/etchv/ai-preferences/etchv-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from etchv's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Watermarking
- Media
- Security
- Developer Tools
---
