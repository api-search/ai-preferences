---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: only those Interface Tools and Connected Tools expressly approved by Customer shall constitute Customer Approved Tools
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: such third parties may use Input and Output as necessary to provide the Data Platform
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://upstream.auto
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
name: Upstream Security
provenance_date: '2026-11-10'
provider_name: Upstream Security
provider_slug: upstream-security
slug: upstream-security-ai-preferences
source_date: '2026-11-10'
source_filename: upstream-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://upstream.io/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Upstream Security\naid: upstream-security\nurl: https://upstream.io/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: such third parties may use Input and Output as necessary to provide the Data Platform\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: only those Interface Tools and Connected Tools expressly approved by Customer shall constitute Customer\n    Approved Tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://upstream.auto\n"
source_yaml_url: https://artifacts.apis.io/upstream-security/ai-preferences/upstream-security-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Upstream Security's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Automotive
- Connected Vehicles
- Mobility
- IoT
- Threat Intelligence
---
