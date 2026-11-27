---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempts to circumvent limits via automation, spoofing, or other means violate these Terms.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by "bots" or other automated methods are not permitted.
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
    llms_txt_url: https://www.modular.com/llms.txt
    x-probed: https://www.modular.com
  train_ai:
    stance: prohibited
    text: (iv) reverse engineer, decompile, or disassemble the Modular Platform or Modular IP including through the use of AI Technologies to create any AI-Derived Works, except to the limited extent permitted by applicable law;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Modular
provenance_date: '2026-11-10'
provider_name: Modular
provider_slug: modular
slug: modular-ai-preferences
source_date: '2026-11-10'
source_filename: modular-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.modular.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Modular\naid: modular\nurl: https://www.modular.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (iv) reverse engineer, decompile, or disassemble the Modular Platform or Modular IP including through the\n    use of AI Technologies to create any AI-Derived Works, except to the limited extent permitted by applicable\n    law;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: prohibited\n\
  \  text: Attempts to circumvent limits via automation, spoofing, or other means violate these Terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.modular.com/llms.txt\n  x-probed: https://www.modular.com\n"
source_yaml_url: https://artifacts.apis.io/modular/ai-preferences/modular-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Modular's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- LLM
- GPU
- Developer Tools
- Infrastructure
---
