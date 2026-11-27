---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated means to access the Site, or gain unauthorized access to the Site or to any account or computer system connected to the Site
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
    x-probed: https://converus.com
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
name: Converus
provenance_date: '2026-11-09'
provider_name: Converus
provider_slug: converus
slug: converus-ai-preferences
source_date: '2026-11-09'
source_filename: converus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://converus.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Converus\naid: converus\nurl: https://converus.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated means to access the Site, or gain unauthorized access to the Site or to any account or computer\n    system connected to the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://converus.com\n"
source_yaml_url: https://artifacts.apis.io/converus/ai-preferences/converus-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Converus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Lie Detection
- Artificial Intelligence
- Security
- Government
---
