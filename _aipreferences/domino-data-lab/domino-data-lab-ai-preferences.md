---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Abuse or excessively frequent requests to Domino may result in the temporary or permanent suspension of your account’s access.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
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
    llms_txt_url: https://domino.ai/llms.txt
    x-probed: https://domino.ai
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
name: Domino Data Lab
provenance_date: '2026-11-09'
provider_name: Domino Data Lab
provider_slug: domino-data-lab
slug: domino-data-lab-ai-preferences
source_date: '2026-11-09'
source_filename: domino-data-lab-ai-preferences.yml
source_heading: AI Preferences
source_page: https://domino.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Domino Data Lab\naid: domino-data-lab\nurl: https://domino.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: Abuse or excessively frequent requests to Domino may result in the temporary or permanent suspension of\n    your account’s access.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://domino.ai/llms.txt\n  x-probed: https://domino.ai\n"
source_yaml_url: https://artifacts.apis.io/domino-data-lab/ai-preferences/domino-data-lab-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Domino Data Lab's own page on 2026-11-09.
synthetic: false
tags:
- Company
- MLOps
- Data Science
- Machine Learning
- AI Platform
- Model Monitoring
- Enterprise AI
---
