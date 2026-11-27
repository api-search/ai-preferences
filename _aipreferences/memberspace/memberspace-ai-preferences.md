---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access the Services for any purpose without our express prior written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This includes connections to AI services such as ChatGPT (OpenAI), Claude (Anthropic), and other services MemberSpace expressly authorizes.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://memberspace.com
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
name: MemberSpace
provenance_date: '2026-11-10'
provider_name: MemberSpace
provider_slug: memberspace
slug: memberspace-ai-preferences
source_date: '2026-11-10'
source_filename: memberspace-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.memberspace.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MemberSpace\naid: memberspace\nurl: https://www.memberspace.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This includes connections to AI services such as ChatGPT (OpenAI), Claude (Anthropic), and other services\n    MemberSpace expressly authorizes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access the Services for any purpose without\n    our express\
  \ prior written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://memberspace.com\n"
source_yaml_url: https://artifacts.apis.io/memberspace/ai-preferences/memberspace-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from MemberSpace's own page on 2026-11-10.
synthetic: false
tags:
- Software-as-a-Service
- Membership
- Payments
- Community
- Integration
- Company
---
