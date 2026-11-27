---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means to scrape or crawl any Web pages contained in the Site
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
    x-probed: https://www.hanoverpark.com
  train_ai:
    stance: prohibited
    text: engage in spidering or harvesting, or participate in the use of software, including spyware, designed to collect data from the Site or Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hanover Park
provenance_date: '2026-11-09'
provider_name: Hanover Park
provider_slug: hanover-park
slug: hanover-park-ai-preferences
source_date: '2026-11-09'
source_filename: hanover-park-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hanoverpark.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hanover Park\naid: hanover-park\nurl: https://www.hanoverpark.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: engage in spidering or harvesting, or participate in the use of software, including spyware, designed to\n    collect data from the Site or Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means to scrape or crawl any Web pages contained in the Site\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hanoverpark.com\n"
source_yaml_url: https://artifacts.apis.io/hanover-park/ai-preferences/hanover-park-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hanover Park's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise Software
- Fund Administration
- Private Equity
- Venture Capital
- Fintech
- Financial Operations
- Artificial Intelligence
- ERP
- Back Office
---
