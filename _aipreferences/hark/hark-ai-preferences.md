---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Unless explicitly permitted by us under these Terms, access our Services through the use of automated measures (including but not limited to bots, scripts or otherwise).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We require these providers to protect your Content under terms consistent with our Privacy Policy, and we contractually prohibit them from using your Content for any other purpose, including to train their own models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://hark.com
  train_ai:
    stance: prohibited
    text: We do not use your Content (including Memory and Third-Party Account Content), your Actions, or anything else from your Account to train AI or machine learning models, except the Feedback you choose to send us (see Section 9).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hark
provenance_date: '2026-11-09'
provider_name: Hark
provider_slug: hark
slug: hark-ai-preferences
source_date: '2026-11-09'
source_filename: hark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hark.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hark\naid: hark\nurl: https://hark.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content (including Memory and Third-Party Account Content), your Actions, or anything\n    else from your Account to train AI or machine learning models, except the Feedback you choose to send us (see\n    Section 9).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We require these providers to protect your Content under terms consistent with our Privacy Policy, and we\n    contractually prohibit them from using your\
  \ Content for any other purpose, including to train their own models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Unless explicitly permitted by us under these Terms, access our Services through the use of automated measures\n    (including but not limited to bots, scripts or otherwise).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hark.com\n"
source_yaml_url: https://artifacts.apis.io/hark/ai-preferences/hark-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Hark's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Foundation Models
- Agents
- Consumer Hardware
- Consumer Electronics
- Devices
- Assistant
- Pre-Product
---
