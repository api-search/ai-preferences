---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use any robot, spider or other device to monitor the Site in any manner.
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
    x-probed: https://www.arria.com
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
name: Arria NLG
provenance_date: '2026-11-09'
provider_name: Arria NLG
provider_slug: arria-nlg
slug: arria-nlg-ai-preferences
source_date: '2026-11-09'
source_filename: arria-nlg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arria.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arria NLG\naid: arria-nlg\nurl: https://www.arria.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use any robot, spider or other device to monitor the Site in any manner.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.arria.com\n"
source_yaml_url: https://artifacts.apis.io/arria-nlg/ai-preferences/arria-nlg-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arria NLG's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Generative AI
- Natural Language Generation
- Enterprise Software
- Financial Services
---
