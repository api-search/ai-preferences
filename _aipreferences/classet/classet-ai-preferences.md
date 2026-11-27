---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated bots or scripts to apply to jobs or interact with the platform.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.classet.ai/llms.txt
    x-probed: https://www.classet.ai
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
name: Classet
provenance_date: '2026-11-09'
provider_name: Classet
provider_slug: classet
slug: classet-ai-preferences
source_date: '2026-11-09'
source_filename: classet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.classet.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Classet\naid: classet\nurl: https://www.classet.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Use automated bots or scripts to apply to jobs or interact with the platform.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.classet.ai/llms.txt\n  x-probed: https://www.classet.ai\n"
source_yaml_url: https://artifacts.apis.io/classet/ai-preferences/classet-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Classet's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Recruiting
- Applicant Tracking
- Automation
- Enterprise
---
