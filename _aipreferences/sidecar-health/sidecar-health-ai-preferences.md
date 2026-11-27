---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To use any data mining, robots, scrapers, or similar data gathering or extraction methods in connection with this Website
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Any information or responses provided through automated or artificial intelligence-enabled features are provided for general informational purposes only and do not constitute medical, legal, coverage, or other professional advice.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sidecarhealth.com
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
name: Sidecar Health
provenance_date: '2026-11-10'
provider_name: Sidecar Health
provider_slug: sidecar-health
slug: sidecar-health-ai-preferences
source_date: '2026-11-10'
source_filename: sidecar-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sidecarhealth.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sidecar Health\naid: sidecar-health\nurl: https://www.sidecarhealth.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Any information or responses provided through automated or artificial intelligence-enabled features are\n    provided for general informational purposes only and do not constitute medical, legal, coverage, or other professional\n    advice.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To use any data mining,\
  \ robots, scrapers, or similar data gathering or extraction methods in connection\n    with this Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sidecarhealth.com\n"
source_yaml_url: https://artifacts.apis.io/sidecar-health/ai-preferences/sidecar-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Sidecar Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health Insurance
- Healthcare
- Insurance
- Employer Benefits
- ACA
- Health Plans
- Price Transparency
---
