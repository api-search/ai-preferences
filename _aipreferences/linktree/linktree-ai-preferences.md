---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not, as a user, a Profile Visitor or in any other capacity, use scripts, bots, scraping tools or other automated means or processes to access, download, extract, aggregate or otherwise collect content or information from Linktree user profiles or the Platform.
  agent_onboarding:
    stance: prohibited
    text: You also agree that you will not use automated devices such as bots or scripts to create multiple accounts.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: we may process and store Inputs and Output (including conversation history) and share them with service providers (including AI model providers) for providing, maintaining, securing, and improving the AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://linktr.ee/llms.txt
    x-probed: https://linktr.ee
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
name: Linktree
provenance_date: '2026-11-09'
provider_name: Linktree
provider_slug: linktree
slug: linktree-ai-preferences
source_date: '2026-11-09'
source_filename: linktree-ai-preferences.yml
source_heading: AI Preferences
source_page: https://linktr.ee/s/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Linktree\naid: linktree\nurl: https://linktr.ee/s/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we may process and store Inputs and Output (including conversation history) and share them with service\n    providers (including AI model providers) for providing, maintaining, securing, and improving the AI Features\nagent_onboarding:\n  stance: prohibited\n  text: You also agree that you will not use automated devices such as bots or scripts to create multiple accounts.\nagent_actions:\n  stance:\
  \ prohibited\n  text: You must not, as a user, a Profile Visitor or in any other capacity, use scripts, bots, scraping tools or\n    other automated means or processes to access, download, extract, aggregate or otherwise collect content or information\n    from Linktree user profiles or the Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://linktr.ee/llms.txt\n  x-probed: https://linktr.ee\n"
source_yaml_url: https://artifacts.apis.io/linktree/ai-preferences/linktree-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Linktree's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- Link-in-bio
- Creator Economy
- Social Media
- Marketing
- Analytics
- MCP
- Agents
- Developer Tools
- Australia
---
