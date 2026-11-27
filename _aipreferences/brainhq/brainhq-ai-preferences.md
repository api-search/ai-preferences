---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: introduce software or automated agents or scripts to the Apps so as to produce multiple accounts, generate automated searches, requests, and queries, or to strip, scrape, or mine data from the Apps.
  agent_onboarding:
    stance: prohibited
    text: so as to produce multiple accounts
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
    x-probed: https://www.brainhq.com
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
name: BrainHQ
provenance_date: '2026-11-09'
provider_name: BrainHQ
provider_slug: brainhq
slug: brainhq-ai-preferences
source_date: '2026-11-09'
source_filename: brainhq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brainhq.com/en-us/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BrainHQ\naid: brainhq\nurl: https://www.brainhq.com/en-us/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: so as to produce multiple accounts\nagent_actions:\n  stance: prohibited\n  text: introduce software or automated agents or scripts to the Apps so as to produce multiple accounts, generate\n    automated searches, requests, and queries, or to strip, scrape, or mine data from the Apps.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.brainhq.com\n"
source_yaml_url: https://artifacts.apis.io/brainhq/ai-preferences/brainhq-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from BrainHQ's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Brain Training
- Cognitive Health
- Software-as-a-Service
- Posit-Science
---
