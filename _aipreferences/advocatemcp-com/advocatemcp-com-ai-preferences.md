---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You may not create a business-owner account without an invitation from us.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: publishing it as a structured profile that AI systems and other third parties may access and display
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://app.advocatemcp.com/biz/advocate/llms.txt
    x-probed: https://advocatemcp.com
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
name: Advocate
provenance_date: '2026-11-09'
provider_name: Advocate
provider_slug: advocatemcp-com
slug: advocatemcp-com-ai-preferences
source_date: '2026-11-09'
source_filename: advocatemcp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.advocatemcp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Advocate\naid: advocatemcp-com\nurl: https://app.advocatemcp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: publishing it as a structured profile that AI systems and other third parties may access and display\nagent_onboarding:\n  stance: prohibited\n  text: You may not create a business-owner account without an invitation from us.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://app.advocatemcp.com/biz/advocate/llms.txt\n  x-probed: https://advocatemcp.com\n"
source_yaml_url: https://artifacts.apis.io/advocatemcp-com/ai-preferences/advocatemcp-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
summary_line: 2 quoted statements, read from Advocate's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Business
- Directory
- Local
- Services
---
