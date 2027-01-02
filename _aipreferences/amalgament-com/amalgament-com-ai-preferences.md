---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: you authorize the workspace to act in that account within the permissions you grant, including sending email or creating records when you or an automation you set up asks it to.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including sending it to the AI provider that serves a request you make
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://amalgament.com/llms.txt
    x-probed: https://amalgament.com
  train_ai:
    stance: prohibited
    text: We do not use your content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amalgament
provenance_date: '2026-11-09'
provider_name: Amalgament
provider_slug: amalgament-com
slug: amalgament-com-ai-preferences
source_date: '2026-11-09'
source_filename: amalgament-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amalgament.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amalgament\naid: amalgament-com\nurl: https://amalgament.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including sending it to the AI provider that serves a request you make\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: you authorize the workspace to act in that account within the permissions you grant, including sending email\n    or creating records when you or an automation you set up asks\
  \ it to.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amalgament.com/llms.txt\n  x-probed: https://amalgament.com\n"
source_yaml_url: https://artifacts.apis.io/amalgament-com/ai-preferences/amalgament-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Amalgament's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Technical Team
- Automation
- Small Business
- Artificial Intelligence
---
