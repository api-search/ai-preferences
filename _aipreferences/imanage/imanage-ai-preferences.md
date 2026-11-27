---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you do not have permission to crawl, sell, sublicense, distribute, display, store, copy, modify or decompile or disassemble, reverse engineer, translate or transfer the materials on iManage websites.
  agent_onboarding:
    stance: prohibited
    text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Where iManage uses AI Services, iManage will process and store your inputs and outputs solely for the purpose of providing the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://imanage.com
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
name: iManage
provenance_date: '2026-11-09'
provider_name: iManage
provider_slug: imanage
slug: imanage-ai-preferences
source_date: '2026-11-09'
source_filename: imanage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://imanage.com/about/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: iManage\naid: imanage\nurl: https://imanage.com/about/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Where iManage uses AI Services, iManage will process and store your inputs and outputs solely for the purpose\n    of providing the Services.\nagent_onboarding:\n  stance: prohibited\n  text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces\nagent_actions:\n  stance: prohibited\n  text: you do not have permission to crawl,\
  \ sell, sublicense, distribute, display, store, copy, modify or decompile\n    or disassemble, reverse engineer, translate or transfer the materials on iManage websites.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://imanage.com\n"
source_yaml_url: https://artifacts.apis.io/imanage/ai-preferences/imanage-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from iManage's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Knowledge Work
- Legal Tech
- Professional Services
---
