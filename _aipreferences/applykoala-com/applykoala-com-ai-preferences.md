---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using scripts or AI tools to manage your own data is fine, as long as it stays within normal use.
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
    llms_txt_url: https://applykoala.com/llms.txt
    x-probed: https://applykoala.com
  train_ai:
    stance: prohibited
    text: we never sell it, show it to anyone, or use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ApplyKoala
provenance_date: '2026-11-09'
provider_name: ApplyKoala
provider_slug: applykoala-com
slug: applykoala-com-ai-preferences
source_date: '2026-11-09'
source_filename: applykoala-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://applykoala.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ApplyKoala\naid: applykoala-com\nurl: https://applykoala.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we never sell it, show it to anyone, or use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Using scripts or AI tools to manage your own data is fine, as long as it stays within normal use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://applykoala.com/llms.txt\n  x-probed: https://applykoala.com\n"
source_yaml_url: https://artifacts.apis.io/applykoala-com/ai-preferences/applykoala-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ApplyKoala's own page on 2026-11-09.
synthetic: false
tags:
- Job-Tracker
- Artificial Intelligence
- Free
- Chrome Extension
- Recruiting
---
