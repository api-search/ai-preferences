---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, intelligent agent, other automatic device or manual process, or automated systems to search, monitor or copy our web pages, data, content or other materials contained herein
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'The AI Service(s) must be used: in compliance with all applicable laws, regulations, government orders and decrees'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.bny.com
  train_ai:
    stance: conditional
    text: Generate Output for the express purpose of creating synthetic training data to develop or train AI models or systems that have substantially similar functionality to the AI Service(s)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BNY Mellon
provenance_date: '2026-11-09'
provider_name: BNY Mellon
provider_slug: bny-mellon
slug: bny-mellon-ai-preferences
source_date: '2026-11-09'
source_filename: bny-mellon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bny.com/corporate/global/en/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BNY Mellon\naid: bny-mellon\nurl: https://www.bny.com/corporate/global/en/terms-of-use.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Generate Output for the express purpose of creating synthetic training data to develop or train AI models\n    or systems that have substantially similar functionality to the AI Service(s)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'The AI Service(s) must be used: in compliance with all applicable laws, regulations, government orders\n    and decrees'\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: Use any robot, spider, intelligent agent, other automatic device or manual process, or automated systems\n    to search, monitor or copy our web pages, data, content or other materials contained herein\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bny.com\n"
source_yaml_url: https://artifacts.apis.io/bny-mellon/ai-preferences/bny-mellon-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from BNY Mellon's own page on 2026-11-09.
synthetic: false
tags:
- Financial Services
- Banking
- United States
- Custody Bank
- Treasury Services
- Payments
- Digital Assets
- Open Finance
---
