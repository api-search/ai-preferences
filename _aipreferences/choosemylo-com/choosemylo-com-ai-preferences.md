---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) automate, scrape, reverse-engineer, decompile, or probe the tool for security, rate, or structural information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: may be invoked by third-party artificial intelligence platforms, including but not limited to Anthropic Claude, OpenAI ChatGPT, Google Gemini, Microsoft Copilot
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://choosemylo.com/llms.txt
    x-probed: https://choosemylo.com
  train_ai:
    stance: conditional
    text: (d) use AI Tool output to train, fine-tune, or benchmark any model without Mylo’s prior written consent
  train_genai:
    stance: conditional
    text: (d) use AI Tool output to train, fine-tune, or benchmark any model without Mylo’s prior written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mylo
provenance_date: '2026-11-09'
provider_name: Mylo
provider_slug: choosemylo-com
slug: choosemylo-com-ai-preferences
source_date: '2026-11-09'
source_filename: choosemylo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://choosemylo.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mylo\naid: choosemylo-com\nurl: https://choosemylo.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (d) use AI Tool output to train, fine-tune, or benchmark any model without Mylo’s prior written consent\ntrain_genai:\n  stance: conditional\n  text: (d) use AI Tool output to train, fine-tune, or benchmark any model without Mylo’s prior written consent\nai_use:\n  stance: allowed\n  text: may be invoked by third-party artificial intelligence platforms, including but not limited to Anthropic\n    Claude, OpenAI ChatGPT, Google Gemini, Microsoft Copilot\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) automate, scrape, reverse-engineer, decompile, or probe the tool for security, rate, or structural information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://choosemylo.com/llms.txt\n  x-probed: https://choosemylo.com\n"
source_yaml_url: https://artifacts.apis.io/choosemylo-com/ai-preferences/choosemylo-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Mylo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Insurance Brokerage
- Small Business
- Quotes
- MCP
---
