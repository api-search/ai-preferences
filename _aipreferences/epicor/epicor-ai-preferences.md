---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may not modify, reproduce, distribute, display, perform or otherwise use the Content for any public or commercial purpose, in any form or by any means, including, without limitation, electronic (including without limitation screen scraping)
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
    llms_txt_url: https://www.epicor.com/llms.txt
    x-probed: https://www.epicor.com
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
name: Epicor
provenance_date: '2026-11-09'
provider_name: Epicor
provider_slug: epicor
slug: epicor-ai-preferences
source_date: '2026-11-09'
source_filename: epicor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.epicor.com/en-us/company/compliance/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Epicor\naid: epicor\nurl: https://www.epicor.com/en-us/company/compliance/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may not modify, reproduce, distribute, display, perform or otherwise use the Content for any public\n    or commercial purpose, in any form or by any means, including, without limitation, electronic (including without\n    limitation screen scraping)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.epicor.com/llms.txt\n  x-probed: https://www.epicor.com\n"
source_yaml_url: https://artifacts.apis.io/epicor/ai-preferences/epicor-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Epicor's own page on 2026-11-09.
synthetic: false
tags:
- ERP
- Manufacturing
- Distribution
- Enterprise
- REST
- Fortune 500
---
