---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, search, or create accounts for the Services by any means other than our supported interfaces;
  agent_onboarding:
    stance: prohibited
    text: Access, search, or create accounts for the Services by any means other than our supported interfaces;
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
    llms_txt_url: null
    x-probed: https://clarifyhealth.com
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
name: Clarify Health
provenance_date: '2026-11-09'
provider_name: Clarify Health
provider_slug: clarify-health
slug: clarify-health-ai-preferences
source_date: '2026-11-09'
source_filename: clarify-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clarifyhealth.com/acceptable-use-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clarify Health\naid: clarify-health\nurl: https://clarifyhealth.com/acceptable-use-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Access, search, or create accounts for the Services by any means other than our supported interfaces;\nagent_actions:\n  stance: prohibited\n  text: Access, search, or create accounts for the Services by any means other than our supported interfaces;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://clarifyhealth.com\n"
source_yaml_url: https://artifacts.apis.io/clarify-health/ai-preferences/clarify-health-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Clarify Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Tech
- Healthcare Analytics
- Health Data
- Outcomes
- Referral Intelligence
- Payers
- Life Sciences
---
