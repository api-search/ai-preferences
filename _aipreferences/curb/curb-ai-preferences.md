---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application, automated agent or other manual or automatic device to retrieve, index, scrape, data mine, monitor, copy or circumvent the navigational structure or presentation of the Site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: or provide Site content as a prompt, input, grounding source or training material for any such system, without our express prior written consent.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.curb.com
  train_ai:
    stance: prohibited
    text: you shall not use Site content or information to develop, train, test, validate, fine-tune or improve any software tool, service, machine-learning algorithm or artificial-intelligence system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Curb
provenance_date: '2026-11-09'
provider_name: Curb
provider_slug: curb
slug: curb-ai-preferences
source_date: '2026-11-09'
source_filename: curb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.curb.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Curb\naid: curb\nurl: https://www.curb.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you shall not use Site content or information to develop, train, test, validate, fine-tune or improve any\n    software tool, service, machine-learning algorithm or artificial-intelligence system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: or provide Site content as a prompt, input, grounding source or training material for any such system, without\n    our express prior written consent.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search/retrieval application, automated agent or other manual or automatic device\n    to retrieve, index, scrape, data mine, monitor, copy or circumvent the navigational structure or presentation\n    of the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.curb.com\n"
source_yaml_url: https://artifacts.apis.io/curb/ai-preferences/curb-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Curb's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Entertainment
- Record Labels
- Media
---
