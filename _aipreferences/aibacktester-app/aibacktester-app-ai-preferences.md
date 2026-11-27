---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Please don’t try to get around it, attack or overload the service, scrape it, or resell access to it.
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
    x-probed: https://aibacktester.app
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
name: AI Backtester
provenance_date: '2026-11-09'
provider_name: AI Backtester
provider_slug: aibacktester-app
slug: aibacktester-app-ai-preferences
source_date: '2026-11-09'
source_filename: aibacktester-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aibacktester.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI Backtester\naid: aibacktester-app\nurl: https://aibacktester.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Please don’t try to get around it, attack or overload the service, scrape it, or resell access to it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aibacktester.app\n"
source_yaml_url: https://artifacts.apis.io/aibacktester-app/ai-preferences/aibacktester-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AI Backtester's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Cryptocurrency
- Backtesting
- Finance
- Automation
---
