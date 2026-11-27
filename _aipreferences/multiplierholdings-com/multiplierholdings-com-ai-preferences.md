---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) use automated means to access the Platform;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Where enabled, you may also use the AI Features described below.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.multiplierholdings.com
  train_ai:
    stance: prohibited
    text: but will not be used to train AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Multiplier
provenance_date: '2026-11-10'
provider_name: Multiplier
provider_slug: multiplierholdings-com
slug: multiplierholdings-com-ai-preferences
source_date: '2026-11-10'
source_filename: multiplierholdings-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.multiplierholdings.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Multiplier\naid: multiplierholdings-com\nurl: https://www.multiplierholdings.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: but will not be used to train AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Where enabled, you may also use the AI Features described below.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (g) use automated means to access the Platform;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.multiplierholdings.com\n"
source_yaml_url: https://artifacts.apis.io/multiplierholdings-com/ai-preferences/multiplierholdings-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Multiplier's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Professional Services
- Technology
- Acquisition
---
