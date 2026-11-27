---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not access the Services through automated or non-human means, except through our official agent (MCP) interface or other automated access we expressly authorize
  agent_onboarding:
    stance: conditional
    text: you accept these Legal Terms and our Privacy Policy by giving the agent your explicit agreement when it presents them to you, before any logo is generated or purchased.
  agent_purchases:
    stance: conditional
    text: an AI agent generates and purchases logos on your behalf
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://brandize.me/llms.txt
    x-probed: https://brandize.me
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
name: Brandize
provenance_date: '2026-11-09'
provider_name: Brandize
provider_slug: brandize-me
slug: brandize-me-ai-preferences
source_date: '2026-11-09'
source_filename: brandize-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brandize.me/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brandize\naid: brandize-me\nurl: https://brandize.me/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: you accept these Legal Terms and our Privacy Policy by giving the agent your explicit agreement when it\n    presents them to you, before any logo is generated or purchased.\nagent_actions:\n  stance: conditional\n  text: You will not access the Services through automated or non-human means, except through our official agent\n    (MCP)\
  \ interface or other automated access we expressly authorize\nagent_purchases:\n  stance: conditional\n  text: an AI agent generates and purchases logos on your behalf\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brandize.me/llms.txt\n  x-probed: https://brandize.me\n"
source_yaml_url: https://artifacts.apis.io/brandize-me/ai-preferences/brandize-me-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Brandize's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Logo
- Design
- Branding
- Software-as-a-Service
- Company
---
