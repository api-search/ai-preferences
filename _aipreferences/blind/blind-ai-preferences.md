---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Actions that disrupt the Service’s servers and/or network systems, using bots, cheating tools, or other technical means to manipulate the Service.
  agent_onboarding:
    stance: conditional
    text: Signing up or accessing the Service in ways not permitted by us.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may also provide content created or generated, in whole or in part, by artificial intelligence or automated technologies, which may be based on Content you or other users post on the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.teamblind.com/llms.txt
    x-probed: https://www.teamblind.com
  train_ai:
    stance: allowed
    text: to use such Content for training artificial intelligence or machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blind
provenance_date: '2026-11-09'
provider_name: Blind
provider_slug: blind
slug: blind-ai-preferences
source_date: '2026-11-09'
source_filename: blind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://us.teamblind.com/setting/term
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blind\naid: blind\nurl: https://us.teamblind.com/setting/term\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to use such Content for training artificial intelligence or machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may also provide content created or generated, in whole or in part, by artificial intelligence or automated\n    technologies, which may be based on Content you or other users post on the Services\nagent_onboarding:\n  stance: conditional\n  text: Signing up or accessing the Service in ways not permitted by us.\n\
  agent_actions:\n  stance: prohibited\n  text: Actions that disrupt the Service’s servers and/or network systems, using bots, cheating tools, or other\n    technical means to manipulate the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.teamblind.com/llms.txt\n  x-probed: https://www.teamblind.com\n"
source_yaml_url: https://artifacts.apis.io/blind/ai-preferences/blind-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Blind's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Social Network
- Professional Network
- Community
- Anonymous
- Careers
- Workplace
---
