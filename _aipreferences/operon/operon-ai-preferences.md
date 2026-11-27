---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access them by automated means other than features we provide
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: This includes processing by our service providers, such as our AI provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.operonsolutions.com/llms.txt
    x-probed: https://www.operonsolutions.com
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Operon
provenance_date: '2026-11-10'
provider_name: Operon
provider_slug: operon
slug: operon-ai-preferences
source_date: '2026-11-10'
source_filename: operon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.operonsolutions.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Operon\naid: operon\nurl: https://www.operonsolutions.com/en/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: This includes processing by our service providers, such as our AI provider.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access them by automated means other than features we provide\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.operonsolutions.com/llms.txt\n  x-probed: https://www.operonsolutions.com\n"
source_yaml_url: https://artifacts.apis.io/operon/ai-preferences/operon-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Operon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Manufacturing
- Industrial
- Engineering
- Artificial Intelligence
- P&ID
- Process Industries
- Chemical Engineering
- Data Intelligence
- DEXPI
---
