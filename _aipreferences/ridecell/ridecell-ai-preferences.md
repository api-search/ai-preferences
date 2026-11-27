---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use of any manual or automated software, devices or other processes to “crawl” or “spider” any web pages contained in the Website (including, without limitation, the use of robots, bots, spiders, scrapers or any other means to extract pricing, product, service or other data from the Service)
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://ridecell.com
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
name: Ridecell
provenance_date: '2026-11-10'
provider_name: Ridecell
provider_slug: ridecell
slug: ridecell-ai-preferences
source_date: '2026-11-10'
source_filename: ridecell-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ridecell.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ridecell\naid: ridecell\nurl: https://ridecell.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use of any manual or automated software, devices or other processes to “crawl” or “spider” any web pages\n    contained in the Website (including, without limitation, the use of robots, bots, spiders, scrapers or any other\n    means to extract pricing, product, service or other data from the\
  \ Service)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ridecell.com\n"
source_yaml_url: https://artifacts.apis.io/ridecell/ai-preferences/ridecell-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ridecell's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise Saas
- Fleet Management
- Mobility
- Automotive
- Artificial Intelligence
- Asset Intelligence
- Automation
---
