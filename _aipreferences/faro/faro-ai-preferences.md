---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or launch any automated system, including without limitation, “robots”, “spiders”, “offline readers”, etc. that access the Site in any manner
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
    x-probed: https://farohealth.com
  train_ai:
    stance: prohibited
    text: Use any part of the Content to train, directly or indirectly, any artificial intelligence system or tool
  train_genai:
    stance: prohibited
    text: Use any part of the Content to train, directly or indirectly, any artificial intelligence system or tool
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Faro
provenance_date: '2026-11-09'
provider_name: Faro
provider_slug: faro
slug: faro-ai-preferences
source_date: '2026-11-09'
source_filename: faro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://faro.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Faro\naid: faro\nurl: https://faro.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any part of the Content to train, directly or indirectly, any artificial intelligence system or tool\ntrain_genai:\n  stance: prohibited\n  text: Use any part of the Content to train, directly or indirectly, any artificial intelligence system or tool\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or launch any automated system, including without limitation, “robots”, “spiders”, “offline\
  \ readers”,\n    etc. that access the Site in any manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://farohealth.com\n"
source_yaml_url: https://artifacts.apis.io/faro/ai-preferences/faro-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Faro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Clinical Development
- Clinical Trials
- Healthcare
- Life Sciences
- Artificial Intelligence
- Biopharma
- Protocol Authoring
- Workflow Automation
---
