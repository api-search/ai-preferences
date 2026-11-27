---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatically or programmatically extract data or Output, such as for “scraping”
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://sesame.com
  train_ai:
    stance: prohibited
    text: Use or direct or permit a third party to use the Services, any Output, or any other information generated, received or derived from the Services to create, develop, train, test, or otherwise improve (or create training data for) any artificial intelligence, machine learning, or language learning models or systems
  train_genai:
    stance: prohibited
    text: Use or direct or permit a third party to use the Services, any Output, or any other information generated, received or derived from the Services to create, develop, train, test, or otherwise improve (or create training data for) any artificial intelligence, machine learning, or language learning models or systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sesame
provenance_date: '2026-11-10'
provider_name: Sesame
provider_slug: sesame-com
slug: sesame-com-ai-preferences
source_date: '2026-11-10'
source_filename: sesame-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sesame.com/aup
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sesame\naid: sesame-com\nurl: https://www.sesame.com/aup\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use or direct or permit a third party to use the Services, any Output, or any other information generated,\n    received or derived from the Services to create, develop, train, test, or otherwise improve (or create training\n    data for) any artificial intelligence, machine learning, or language learning models or systems\ntrain_genai:\n  stance: prohibited\n  text: Use or direct or permit a third party to use the Services, any Output, or any other information generated,\n    received\
  \ or derived from the Services to create, develop, train, test, or otherwise improve (or create training\n    data for) any artificial intelligence, machine learning, or language learning models or systems\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatically or programmatically extract data or Output, such as for “scraping”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sesame.com\n"
source_yaml_url: https://artifacts.apis.io/sesame-com/ai-preferences/sesame-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Sesame's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Personal Agents
- Productivity
- Privacy
---
