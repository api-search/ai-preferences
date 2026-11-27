---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, website search/retrieval application, or other automated device, process or means to access, retrieve or index any portion of the Site or the Services;
  agent_onboarding:
    stance: prohibited
    text: 13.1.5 Create user accounts by automated means or under false or fraudulent pretenses; or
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
    x-probed: https://voxy.com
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
name: Voxy
provenance_date: '2026-11-10'
provider_name: Voxy
provider_slug: voxy
slug: voxy-ai-preferences
source_date: '2026-11-10'
source_filename: voxy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://voxy.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Voxy\naid: voxy\nurl: https://voxy.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 13.1.5 Create user accounts by automated means or under false or fraudulent pretenses; or\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, website search/retrieval application, or other automated device, process or means\n    to access, retrieve or index any portion of the Site or the Services;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://voxy.com\n"
source_yaml_url: https://artifacts.apis.io/voxy/ai-preferences/voxy-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Voxy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Language Learning
- Artificial Intelligence
- Corporate Training
- Education
---
