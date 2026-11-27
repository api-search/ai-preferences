---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't share your sign-in, resell the data, or copy it in bulk with scripts or bots.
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
    llms_txt_url: https://acrescout.ca/llms.txt
    x-probed: https://acrescout.ca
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
name: AcreScout
provenance_date: '2026-11-09'
provider_name: AcreScout
provider_slug: acrescout-ca
slug: acrescout-ca-ai-preferences
source_date: '2026-11-09'
source_filename: acrescout-ca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://acrescout.ca/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AcreScout\naid: acrescout-ca\nurl: https://acrescout.ca/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don't share your sign-in, resell the data, or copy it in bulk with scripts or bots.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://acrescout.ca/llms.txt\n  x-probed: https://acrescout.ca\n"
source_yaml_url: https://artifacts.apis.io/acrescout-ca/ai-preferences/acrescout-ca-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AcreScout's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Canada
- Land Listings
- Data Aggregation
- Open Data
---
