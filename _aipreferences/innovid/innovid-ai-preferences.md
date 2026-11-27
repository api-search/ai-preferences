---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, other automated device or manual process to monitor or copy any content or software from the Sites
  agent_onboarding:
    stance: prohibited
    text: Registration of more than one account per individual, and/or automatic generation of multiple accounts, are not permitted without our prior written consent.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: From time to time, the Sites may make available artificial intelligence software and/or tools to enable you to perform or use certain functionalities
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.innovid.com/llms.txt
    x-probed: https://www.innovid.com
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
name: Innovid
provenance_date: '2026-11-09'
provider_name: Innovid
provider_slug: innovid
slug: innovid-ai-preferences
source_date: '2026-11-09'
source_filename: innovid-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.innovid.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Innovid\naid: innovid\nurl: https://www.innovid.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: From time to time, the Sites may make available artificial intelligence software and/or tools to enable\n    you to perform or use certain functionalities\nagent_onboarding:\n  stance: prohibited\n  text: Registration of more than one account per individual, and/or automatic generation of multiple accounts,\n    are not permitted without our prior written consent.\nagent_actions:\n  stance:\
  \ prohibited\n  text: Use any robot, spider, other automated device or manual process to monitor or copy any content or software\n    from the Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.innovid.com/llms.txt\n  x-probed: https://www.innovid.com\n"
source_yaml_url: https://artifacts.apis.io/innovid/ai-preferences/innovid-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Innovid's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Marketing
- Video
- Software-as-a-Service
---
