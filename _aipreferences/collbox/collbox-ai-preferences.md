---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: All access to and use of the Service via mechanical, programmatic, robotic, scripted or any other automated means not provided as part of the Service is strictly prohibited.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: CollBox may use artificial intelligence and machine learning technologies, including those operated by third parties under Section 4.2, for these purposes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://collbox.co
  train_ai:
    stance: conditional
    text: CollBox owns De-identified Data and may use and retain it for any lawful business purpose, including service improvement, model development, benchmarking, research and published reports.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CollBox
provenance_date: '2026-11-09'
provider_name: CollBox
provider_slug: collbox
slug: collbox-ai-preferences
source_date: '2026-11-09'
source_filename: collbox-ai-preferences.yml
source_heading: AI Preferences
source_page: https://collbox.co/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CollBox\naid: collbox\nurl: https://collbox.co/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: CollBox owns De-identified Data and may use and retain it for any lawful business purpose, including service\n    improvement, model development, benchmarking, research and published reports.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: CollBox may use artificial intelligence and machine learning technologies, including those operated by third\n    parties under Section 4.2, for these purposes.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: All access to and use of the Service via mechanical, programmatic, robotic, scripted or any other automated\n    means not provided as part of the Service is strictly prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://collbox.co\n"
source_yaml_url: https://artifacts.apis.io/collbox/ai-preferences/collbox-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from CollBox's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Law
- Finance
- Software-as-a-Service
- Invoicing
---
