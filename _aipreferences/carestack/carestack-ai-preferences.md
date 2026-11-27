---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any scraping, automated access, or other unauthorized access to, and storage of, Services or Content will result in immediate termination of your access to the Services, Content, or your Account if applicable.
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
    llms_txt_url: https://carestack.com/llms.txt
    x-probed: https://www.carestack.com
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
name: CareStack
provenance_date: '2026-11-09'
provider_name: CareStack
provider_slug: carestack
slug: carestack-ai-preferences
source_date: '2026-11-09'
source_filename: carestack-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carestack.com/legal/2020-1/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CareStack\naid: carestack\nurl: https://carestack.com/legal/2020-1/termsofuse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any scraping, automated access, or other unauthorized access to, and storage of, Services or Content will\n    result in immediate termination of your access to the Services, Content, or your Account if applicable.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://carestack.com/llms.txt\n  x-probed: https://www.carestack.com\n"
source_yaml_url: https://artifacts.apis.io/carestack/ai-preferences/carestack-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CareStack's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Dental
- Practice Management
- Electronic Health Records
- Revenue Cycle Management
- Patient Engagement
- Payments
- Software-as-a-Service
---
