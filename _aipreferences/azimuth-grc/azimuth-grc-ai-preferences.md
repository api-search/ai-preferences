---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Induce the model to execute code or perform "agentic" tasks outside of delivering plain-English answers and supporting information in response to textual questions.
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
    content_signals: false
    llms_txt_url: https://www.azimuthgrc.com/llms.txt
    x-probed: https://www.azimuthgrc.com
  train_ai:
    stance: conditional
    text: Azimuth will not include End User data or Personally Identifiable Information ("PII") in the model's training set.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Azimuth GRC
provenance_date: '2026-11-09'
provider_name: Azimuth GRC
provider_slug: azimuth-grc
slug: azimuth-grc-ai-preferences
source_date: '2026-11-09'
source_filename: azimuth-grc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.azimuthgrc.com/subscription-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azimuth GRC\naid: azimuth-grc\nurl: https://www.azimuthgrc.com/subscription-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Azimuth will not include End User data or Personally Identifiable Information (\"PII\") in the model's training\n    set.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Induce the model to execute code or perform \"agentic\" tasks outside of delivering plain-English answers\n    and supporting information in response\
  \ to textual questions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.azimuthgrc.com/llms.txt\n  x-probed: https://www.azimuthgrc.com\n"
source_yaml_url: https://artifacts.apis.io/azimuth-grc/ai-preferences/azimuth-grc-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Azimuth GRC's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Compliance
- Governance
- Risk Management
- Automation
- Software-as-a-Service
---
