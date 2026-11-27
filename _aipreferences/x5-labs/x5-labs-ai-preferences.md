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
    content_signals: true
    llms_txt_url: https://x5labs.com/llms.txt
    x-probed: https://x5labs.com
  train_ai:
    stance: prohibited
    text: Customer data processed through the platform is not used for model training or shared with third parties unless required by law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: X5 Labs
provenance_date: '2026-11-10'
provider_name: X5 Labs
provider_slug: x5-labs
slug: x5-labs-ai-preferences
source_date: '2026-11-10'
source_filename: x5-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://x5labs.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: X5 Labs\naid: x5-labs\nurl: https://x5labs.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer data processed through the platform is not used for model training or shared with third parties\n    unless required by law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://x5labs.com/llms.txt\n\
  \  x-probed: https://x5labs.com\n"
source_yaml_url: https://artifacts.apis.io/x5-labs/ai-preferences/x5-labs-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from X5 Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Governance
- Enterprise
- Automation
---
