---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated means to access the Service other than through documented exports and features
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: To provide these features we send the relevant excerpt of your Customer Content to the AI model providers named in the sub-processor list in the Privacy Policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://greenerahead.com/llms.txt
    x-probed: https://greenerahead.com
  train_ai:
    stance: prohibited
    text: We do not use your Customer Content to train models of our own.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: greenerahead-com
provenance_date: '2026-11-09'
provider_name: greenerahead-com
provider_slug: greenerahead-com
slug: greenerahead-com-ai-preferences
source_date: '2026-11-09'
source_filename: greenerahead-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://greenerahead.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: greenerahead-com\naid: greenerahead-com\nurl: https://greenerahead.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Customer Content to train models of our own.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To provide these features we send the relevant excerpt of your Customer Content to the AI model providers\n    named in the sub-processor list in the Privacy Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated means to access the Service other than\
  \ through documented exports and features\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://greenerahead.com/llms.txt\n  x-probed: https://greenerahead.com\n"
source_yaml_url: https://artifacts.apis.io/greenerahead-com/ai-preferences/greenerahead-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from greenerahead-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- ESG
- Sustainability
- Carbon Accounting
- Climate Strategy
---
