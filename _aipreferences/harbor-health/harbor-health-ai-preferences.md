---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or use automated means to access or scrape the Site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: These tools assist, but do not replace, the clinical judgment of your treating providers or the human review required for coverage determinations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://harborhealth.com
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
name: Harbor Health
provenance_date: '2026-11-09'
provider_name: Harbor Health
provider_slug: harbor-health
slug: harbor-health-ai-preferences
source_date: '2026-11-09'
source_filename: harbor-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://harborhealth.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Harbor Health\naid: harbor-health\nurl: https://harborhealth.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: These tools assist, but do not replace, the clinical judgment of your treating providers or the human review\n    required for coverage determinations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or use automated means to access or scrape the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://harborhealth.com\n"
source_yaml_url: https://artifacts.apis.io/harbor-health/ai-preferences/harbor-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Harbor Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Insurance
- Primary Care
- Specialty Care
- Value-Based Care
- Payer-Provider
- Texas
---
