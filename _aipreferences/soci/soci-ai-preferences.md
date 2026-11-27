---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You must use the AI Services and the generated Output only (i) in a lawful manner and in compliance with all applicable laws, (ii) in accordance with these Terms of Service, our AUP, or any applicable third-party AI provider terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.soci.ai/llms.txt
    x-probed: https://www.soci.ai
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
name: SOCi
provenance_date: '2026-11-10'
provider_name: SOCi
provider_slug: soci
slug: soci-ai-preferences
source_date: '2026-11-10'
source_filename: soci-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.soci.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SOCi\naid: soci\nurl: https://www.soci.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You must use the AI Services and the generated Output only (i) in a lawful manner and in compliance with\n    all applicable laws, (ii) in accordance with these Terms of Service, our AUP, or any applicable third-party\n    AI provider terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.soci.ai/llms.txt\n  x-probed: https://www.soci.ai\n"
source_yaml_url: https://artifacts.apis.io/soci/ai-preferences/soci-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from SOCi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Local Marketing
- Multi-Location
- Reputation Management
- Listings Management
- Social Media Management
- Reviews
- Franchise
- Local SEO
---
