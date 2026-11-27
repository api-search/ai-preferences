---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may not use any scraper, crawler, spider, robot or other automated means of any kind to access or copy data on the Platform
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
    llms_txt_url: https://www.preamble.com/llms.txt
    x-probed: https://preamble.com
  train_ai:
    stance: conditional
    text: 'You must obtain our prior written consent when using Content to: (i) develop any software program, including but not limited to, training a machine learning, artificial intelligence (AI) system, or large language model'
  train_genai:
    stance: conditional
    text: 'You must obtain our prior written consent when using Content to: (i) develop any software program, including but not limited to, training a machine learning, artificial intelligence (AI) system, or large language model'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Preamble
provenance_date: '2026-11-10'
provider_name: Preamble
provider_slug: preamble
slug: preamble-ai-preferences
source_date: '2026-11-10'
source_filename: preamble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.preamble.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Preamble\naid: preamble\nurl: https://www.preamble.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'You must obtain our prior written consent when using Content to: (i) develop any software program, including\n    but not limited to, training a machine learning, artificial intelligence (AI) system, or large language model'\ntrain_genai:\n  stance: conditional\n  text: 'You must obtain our prior written consent when using Content to: (i) develop any software program, including\n    but not limited to, training a machine learning, artificial intelligence (AI) system, or\
  \ large language model'\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may not use any scraper, crawler, spider, robot or other automated means of any kind to access or copy\n    data on the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.preamble.com/llms.txt\n  x-probed: https://preamble.com\n"
source_yaml_url: https://artifacts.apis.io/preamble/ai-preferences/preamble-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Preamble's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cybersecurity
- Artificial Intelligence
- Compliance
- Risk Management
---
