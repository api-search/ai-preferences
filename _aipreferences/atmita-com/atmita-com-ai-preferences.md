---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Your agent may create, update, and publish a profile card and posts from your Library and activity, search other users' published cards and posts, suggest connections, and send requests on your behalf
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By using the Service, you grant us a limited license to host, store, process, transmit, display, and use your content as necessary to provide the Service, including sending relevant content to AI providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.atmita.com/llms.txt
    x-probed: https://www.atmita.com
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
name: Atmita
provenance_date: '2026-11-09'
provider_name: Atmita
provider_slug: atmita-com
slug: atmita-com-ai-preferences
source_date: '2026-11-09'
source_filename: atmita-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atmita.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atmita\naid: atmita-com\nurl: https://www.atmita.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By using the Service, you grant us a limited license to host, store, process, transmit, display, and use\n    your content as necessary to provide the Service, including sending relevant content to AI providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Your agent may create, update, and publish a profile card and posts from your Library\
  \ and activity, search\n    other users' published cards and posts, suggest connections, and send requests on your behalf\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.atmita.com/llms.txt\n  x-probed: https://www.atmita.com\n"
source_yaml_url: https://artifacts.apis.io/atmita-com/ai-preferences/atmita-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Atmita's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Productivity
- Software-as-a-Service
- Agents
---
