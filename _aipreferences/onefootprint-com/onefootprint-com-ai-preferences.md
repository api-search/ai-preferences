---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by One Footprint or other generally available third-party web browsers;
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
    x-probed: https://onefootprint.com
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
name: Footprint
provenance_date: '2026-11-10'
provider_name: Footprint
provider_slug: onefootprint-com
slug: onefootprint-com-ai-preferences
source_date: '2026-11-10'
source_filename: onefootprint-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://onefootprint.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Footprint\naid: onefootprint-com\nurl: https://onefootprint.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided\
  \ by One Footprint or other generally available third-party web\n    browsers;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://onefootprint.com\n"
source_yaml_url: https://artifacts.apis.io/onefootprint-com/ai-preferences/onefootprint-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Footprint's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Risk Management
- ESG
- Sustainability
---
