---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Services through unauthorized automated means or in a manner that unreasonably burdens the Services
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
    x-probed: https://www.botkeeper.com
  train_ai:
    stance: conditional
    text: use the Services to develop or train a competing product using Xendoo confidential or proprietary information, except as expressly authorized in writing
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Botkeeper
provenance_date: '2026-11-09'
provider_name: Botkeeper
provider_slug: botkeeper
slug: botkeeper-ai-preferences
source_date: '2026-11-09'
source_filename: botkeeper-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.botkeeper.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Botkeeper\naid: botkeeper\nurl: https://www.botkeeper.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services to develop or train a competing product using Xendoo confidential or proprietary information,\n    except as expressly authorized in writing\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Services through unauthorized automated means or in a manner that unreasonably burdens the Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.botkeeper.com\n"
source_yaml_url: https://artifacts.apis.io/botkeeper/ai-preferences/botkeeper-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Botkeeper's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accounting
- Bookkeeping
- Financial Services
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Banking Data
- Practice Management
- Small Business
---
