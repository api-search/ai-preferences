---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: attempt to bypass authentication, rate limits or allowances, or probe the Service for weaknesses without our written agreement
  agent_onboarding:
    stance: conditional
    text: Team plans allow several keys on one allowance so that each agent carries its own credential; sharing a single key across unrelated parties is not permitted.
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
    llms_txt_url: https://airsidelabs.com/llms.txt
    x-probed: https://airsidelabs.com
  train_ai:
    stance: prohibited
    text: We do not use your queries to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Airside Labs
provenance_date: '2026-11-09'
provider_name: Airside Labs
provider_slug: airsidelabs-com
slug: airsidelabs-com-ai-preferences
source_date: '2026-11-09'
source_filename: airsidelabs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airsidelabs.com/tools/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Airside Labs\naid: airsidelabs-com\nurl: https://airsidelabs.com/tools/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your queries to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Team plans allow several keys on one allowance so that each agent carries its own credential; sharing a\n    single key across unrelated parties is not permitted.\nagent_actions:\n  stance: conditional\n  text: attempt to bypass authentication, rate limits or allowances, or probe\
  \ the Service for weaknesses without\n    our written agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://airsidelabs.com/llms.txt\n  x-probed: https://airsidelabs.com\n"
source_yaml_url: https://artifacts.apis.io/airsidelabs-com/ai-preferences/airsidelabs-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Airside Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Aviation
- Travel
- Infrastructure
- Platform
---
