---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.cobalt.io/hubfs/llms.txt
    x-probed: https://www.cobalt.io
  train_ai:
    stance: prohibited
    text: it is not used for future training of the LLM
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cobalt
provenance_date: '2026-11-09'
provider_name: Cobalt
provider_slug: cobalt-io
slug: cobalt-io-ai-preferences
source_date: '2026-11-09'
source_filename: cobalt-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cobalt.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cobalt\naid: cobalt-io\nurl: https://www.cobalt.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: it is not used for future training of the LLM\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cobalt.io/hubfs/llms.txt\n  x-probed: https://www.cobalt.io\n"
source_yaml_url: https://artifacts.apis.io/cobalt-io/ai-preferences/cobalt-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cobalt's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Penetration Testing
- Offensive Security
- Software-as-a-Service
- Platform
---
