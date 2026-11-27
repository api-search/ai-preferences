---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means to access the Service except as expressly permitted.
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
    llms_txt_url: https://askcerebrum.org/llms.txt
    x-probed: https://askcerebrum.org
  train_ai:
    stance: conditional
    text: or use them to train a competing model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cerebrum
provenance_date: '2026-11-09'
provider_name: Cerebrum
provider_slug: askcerebrum-org
slug: askcerebrum-org-ai-preferences
source_date: '2026-11-09'
source_filename: askcerebrum-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askcerebrum.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cerebrum\naid: askcerebrum-org\nurl: https://askcerebrum.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: or use them to train a competing model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means to access the Service except as expressly permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://askcerebrum.org/llms.txt\n\
  \  x-probed: https://askcerebrum.org\n"
source_yaml_url: https://artifacts.apis.io/askcerebrum-org/ai-preferences/askcerebrum-org-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cerebrum's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Scientific
- Search
- Open Data
- Education
- Company
---
