---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means (bots, scrapers, crawlers, etc.) to access, monitor, or copy content without our prior written consent.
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
    llms_txt_url: https://www.flowdesk.co/llms.txt
    x-probed: https://www.flowdesk.co
  train_ai:
    stance: prohibited
    text: you shall not conduct, facilitate, authorise, or permit any text or data mining, web scraping, or automated extraction of data in relation to this Website or its content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Flowdesk
provenance_date: '2026-11-09'
provider_name: Flowdesk
provider_slug: flowdesk
slug: flowdesk-ai-preferences
source_date: '2026-11-09'
source_filename: flowdesk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.flowdesk.co/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Flowdesk\naid: flowdesk\nurl: https://www.flowdesk.co/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you shall not conduct, facilitate, authorise, or permit any text or data mining, web scraping, or automated\n    extraction of data in relation to this Website or its content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means (bots, scrapers, crawlers, etc.) to access, monitor, or copy content without our prior\n\
  \    written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.flowdesk.co/llms.txt\n  x-probed: https://www.flowdesk.co\n"
source_yaml_url: https://artifacts.apis.io/flowdesk/ai-preferences/flowdesk-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Flowdesk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Cryptocurrency
- Digital Assets
- Trading
- Liquidity
- Market Maker
- OTC
- WebSocket
---
