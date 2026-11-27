---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion of the Helix Platform or the content posted thereon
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
    llms_txt_url: https://helix.ml/llms.txt
    x-probed: https://helix.ml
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
name: HelixML
provenance_date: '2026-11-09'
provider_name: HelixML
provider_slug: helix-ml
slug: helix-ml-ai-preferences
source_date: '2026-11-09'
source_filename: helix-ml-ai-preferences.yml
source_heading: AI Preferences
source_page: https://helix.ml/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HelixML\naid: helix-ml\nurl: https://helix.ml/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion\n    of the Helix Platform or the content posted thereon\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://helix.ml/llms.txt\n  x-probed: https://helix.ml\n"
source_yaml_url: https://artifacts.apis.io/helix-ml/ai-preferences/helix-ml-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from HelixML's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agent Virtualization
- Security
- Cloud
---
