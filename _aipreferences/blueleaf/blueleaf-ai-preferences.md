---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or launch any automated system, including without limitation, “robots,” “spiders,” or “offline readers,” that accesses the Service in a manner that sends more request messages to the Blueleaf servers in a given period of time than a human can reasonably produce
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
    x-probed: https://blueleaf.com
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
name: BlueLeaf
provenance_date: '2026-11-09'
provider_name: BlueLeaf
provider_slug: blueleaf
slug: blueleaf-ai-preferences
source_date: '2026-11-09'
source_filename: blueleaf-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blueleaf.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BlueLeaf\naid: blueleaf\nurl: https://www.blueleaf.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or launch any automated system, including without limitation, “robots,” “spiders,” or “offline readers,”\n    that accesses the Service in a manner that sends more request messages to the Blueleaf servers in a given period\n    of time than a human can reasonably produce\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blueleaf.com\n"
source_yaml_url: https://artifacts.apis.io/blueleaf/ai-preferences/blueleaf-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BlueLeaf's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Wealth Management
- Fintech
- Financial Advisors
- Investment Reporting
- Account Aggregation
- Client Portal
- OAuth
- Authentication
---
