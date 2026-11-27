---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    content_signals: true
    llms_txt_url: https://masv.io/llms.txt
    x-probed: https://masv.io
  train_ai:
    stance: prohibited
    text: In no event will MASV access the content of the files transferred by the Customer through the Service or use such content to train, fine tune or improve any AI model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MASV Inc.
provenance_date: '2026-11-10'
provider_name: MASV Inc.
provider_slug: masv-inc
slug: masv-inc-ai-preferences
source_date: '2026-11-10'
source_filename: masv-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://masv.io/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MASV Inc.\naid: masv-inc\nurl: https://masv.io/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: In no event will MASV access the content of the files transferred by the Customer through the Service or\n    use such content to train, fine tune or improve any AI model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://masv.io/llms.txt\n  x-probed: https://masv.io\n"
source_yaml_url: https://artifacts.apis.io/masv-inc/ai-preferences/masv-inc-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from MASV Inc.'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- File Transfer
- Media
- Cloud Integration
- Enterprise
---
