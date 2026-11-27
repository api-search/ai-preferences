---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: extraction or scraping of data from Globe Properties via an automated process such as a bot or webcrawler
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
    x-probed: https://www.globelifeinsurance.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: use any data contained in or obtained from Globe Properties to train any large language models or other forms of generative artificial intelligence.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Globe Life
provenance_date: '2026-11-09'
provider_name: Globe Life
provider_slug: globe-life
slug: globe-life-ai-preferences
source_date: '2026-11-09'
source_filename: globe-life-ai-preferences.yml
source_heading: AI Preferences
source_page: https://home.globelifeinsurance.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Globe Life\naid: globe-life\nurl: https://home.globelifeinsurance.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: use any data contained in or obtained from Globe Properties to train any large language models or other\n    forms of generative artificial intelligence.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: extraction or scraping of data from Globe Properties via an automated process such as a bot or webcrawler\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.globelifeinsurance.com\n"
source_yaml_url: https://artifacts.apis.io/globe-life/ai-preferences/globe-life-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Globe Life's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Life Insurance
- Financial Services
- Supplemental Health
- Medicare Supplement
- Insurance Carrier
- Fortune 1000
---
