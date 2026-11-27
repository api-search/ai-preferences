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
    text: Chatbot responses are generated using AI systems that process user input automatically and may not be reviewed by a human.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tomocredit.com/llms.txt
    x-probed: https://tomocredit.com
  train_ai:
    stance: conditional
    text: Chatbot conversations may be monitored, recorded, and retained by TomoCredit for quality assurance, training, compliance, and fraud prevention.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TomoCredit
provenance_date: '2026-11-10'
provider_name: TomoCredit
provider_slug: tomocredit
slug: tomocredit-ai-preferences
source_date: '2026-11-10'
source_filename: tomocredit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tomocredit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TomoCredit\naid: tomocredit\nurl: https://tomocredit.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Chatbot conversations may be monitored, recorded, and retained by TomoCredit for quality assurance, training,\n    compliance, and fraud prevention.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Chatbot responses are generated using AI systems that process user input automatically and may not be reviewed\n    by a human.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tomocredit.com/llms.txt\n  x-probed: https://tomocredit.com\n"
source_yaml_url: https://artifacts.apis.io/tomocredit/ai-preferences/tomocredit-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from TomoCredit's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Credit
- Credit Cards
- Consumer Finance
- Credit Building
---
