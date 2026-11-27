---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: it is strictly forbidden to use automated tools (e.g., bots, crawlers, plugins, scrapers) to interact with the Site/Services without our written consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Conducting data analytics, modeling, A/B testing, market segmentation, and AI-powered processing
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://aisensum.com/llms.txt
    x-probed: https://aisensum.com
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
name: AiSensum
provenance_date: '2026-11-09'
provider_name: AiSensum
provider_slug: aisensum
slug: aisensum-ai-preferences
source_date: '2026-11-09'
source_filename: aisensum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aisensum.com/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AiSensum\naid: aisensum\nurl: https://aisensum.com/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Conducting data analytics, modeling, A/B testing, market segmentation, and AI-powered processing\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: it is strictly forbidden to use automated tools (e.g., bots, crawlers, plugins, scrapers) to interact with\n    the Site/Services without our written consent.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aisensum.com/llms.txt\n  x-probed: https://aisensum.com\n"
source_yaml_url: https://artifacts.apis.io/aisensum/ai-preferences/aisensum-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AiSensum's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Retail
- Food and Beverage
- Hospitality
- Customer Experience
- Enterprise Software
- Southeast Asia
---
