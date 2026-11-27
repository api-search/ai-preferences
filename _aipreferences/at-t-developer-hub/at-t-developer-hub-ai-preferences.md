---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: uses any robot, spider, or other such programmatic or automatic device, inducing but not limited to automated dial-in or inquiry devices, to obtain information from the Site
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
    ai_txt_url: https://www.att.com/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.att.com/llms.txt
    x-probed: https://www.att.com
  train_ai:
    stance: prohibited
    text: systematically collects and uses any Content including the use of any data mining, or similar data gathering and extraction methods
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AT&T Developer Hub
provenance_date: '2026-11-09'
provider_name: AT&T Developer Hub
provider_slug: at-t-developer-hub
slug: at-t-developer-hub-ai-preferences
source_date: '2026-11-09'
source_filename: at-t-developer-hub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.att.com/legal/terms.attWebsiteTermsOfUse.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AT&T Developer Hub\naid: at-t-developer-hub\nurl: https://www.att.com/legal/terms.attWebsiteTermsOfUse.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: systematically collects and uses any Content including the use of any data mining, or similar data gathering\n    and extraction methods\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: uses any robot, spider, or other such programmatic or automatic device, inducing but not limited to automated\n\
  \    dial-in or inquiry devices, to obtain information from the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://www.att.com/ai.txt\n  llms_txt_url: https://www.att.com/llms.txt\n  x-probed: https://www.att.com\n"
source_yaml_url: https://artifacts.apis.io/at-t-developer-hub/ai-preferences/at-t-developer-hub-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AT&T Developer Hub's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 100
- 5G
- Network APIs
- CAMARA
- Connectivity
- Telecommunications
- Edge Computing
- Device Status
- SIM Swap
---
