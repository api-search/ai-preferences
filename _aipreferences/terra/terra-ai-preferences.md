---
claim_count: 2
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
    stance: allowed
    text: To provide the Services, Terra may utilize certain third-party artificial intelligence models and technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://terra.security
  train_ai:
    stance: prohibited
    text: Terra shall ensure that Customer Data will not be used for the training of Terra’s or any third party’s artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Terra
provenance_date: '2026-11-10'
provider_name: Terra
provider_slug: terra
slug: terra-ai-preferences
source_date: '2026-11-10'
source_filename: terra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.terra.security/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Terra\naid: terra\nurl: https://www.terra.security/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Terra shall ensure that Customer Data will not be used for the training of Terra’s or any third party’s\n    artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To provide the Services, Terra may utilize certain third-party artificial intelligence models and technologies\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://terra.security\n"
source_yaml_url: https://artifacts.apis.io/terra/ai-preferences/terra-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Terra's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Penetration Testing
- Offensive Security
- Red Teaming
- Artificial Intelligence
- AI Agents
---
