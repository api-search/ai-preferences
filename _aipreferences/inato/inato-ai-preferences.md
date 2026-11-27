---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, including but not limited to crawling robots, web search or retrieval applications or any other means to retrieve or index all or part of the content of the Website except with Inato's prior and express permission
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
    x-probed: https://inato.com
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
name: Inato
provenance_date: '2026-11-09'
provider_name: Inato
provider_slug: inato
slug: inato-ai-preferences
source_date: '2026-11-09'
source_filename: inato-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.inato.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Inato\naid: inato\nurl: https://www.inato.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, including but not limited to crawling robots, web search or retrieval applications or any\n    other means to retrieve or index all or part of the content of the Website except with Inato's prior and express\n    permission\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://inato.com\n"
source_yaml_url: https://artifacts.apis.io/inato/ai-preferences/inato-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Inato's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Clinical Trials
- Healthcare
- Life Sciences
- Pharmaceuticals
- Clinical Research
- Marketplace
- Artificial Intelligence
---
