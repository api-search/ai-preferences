---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You can connect AI agents to your team through the MCP server. You choose what they may do (read, or read and write) and, per app, whether they may reply to users (off, drafts for your team to approve, or send).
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
    content_signals: true
    llms_txt_url: https://devreply.com/llms.txt
    x-probed: https://devreply.com
  train_ai:
    stance: prohibited
    text: We don't sell it, and we don't use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: devreply-com
provenance_date: '2026-11-09'
provider_name: devreply-com
provider_slug: devreply-com
slug: devreply-com-ai-preferences
source_date: '2026-11-09'
source_filename: devreply-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://devreply.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: devreply-com\naid: devreply-com\nurl: https://devreply.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't sell it, and we don't use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You can connect AI agents to your team through the MCP server. You choose what they may do (read, or read\n    and write) and, per app, whether they may reply to users (off, drafts for your team to approve, or send).\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://devreply.com/llms.txt\n  x-probed: https://devreply.com\n"
source_yaml_url: https://artifacts.apis.io/devreply-com/ai-preferences/devreply-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from devreply-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Chat
- Customer Service
- Mobile
- Web
- Developer Tools
---
