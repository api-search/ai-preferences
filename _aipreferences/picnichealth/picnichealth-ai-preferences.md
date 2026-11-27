---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index the Service in any manner;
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
    llms_txt_url: https://picnichealth.com/llms.txt
    x-probed: https://picnichealth.com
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
name: PicnicHealth
provenance_date: '2026-11-10'
provider_name: PicnicHealth
provider_slug: picnichealth
slug: picnichealth-ai-preferences
source_date: '2026-11-10'
source_filename: picnichealth-ai-preferences.yml
source_heading: AI Preferences
source_page: https://picnichealth.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PicnicHealth\naid: picnichealth\nurl: https://picnichealth.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index\n    the Service in any manner;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://picnichealth.com/llms.txt\n  x-probed: https://picnichealth.com\n"
source_yaml_url: https://artifacts.apis.io/picnichealth/ai-preferences/picnichealth-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PicnicHealth's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Biology
- Health
- Medical Records
- Real-World Data
- Real-World Evidence
- HEOR
- OMOP
- Life Sciences
- Healthcare
---
