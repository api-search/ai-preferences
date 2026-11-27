---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, crawler, or other automated means to access the Services except through official APIs with proper authorization
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: ProProfs Services incorporate artificial intelligence (AI), machine learning, natural language processing, automated content generation, and autonomous AI agents
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://qualaroo.com
  train_ai:
    stance: conditional
    text: 'Free Account Content: For free or trial accounts, Company retains the rights outlined in Section 27a, including the right to use content for AI training purposes, subject to applicable privacy laws.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Freejit
provenance_date: '2026-11-10'
provider_name: Freejit
provider_slug: qualaroo-com
slug: qualaroo-com-ai-preferences
source_date: '2026-11-10'
source_filename: qualaroo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.proprofs.com/policies/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Freejit\naid: qualaroo-com\nurl: https://www.proprofs.com/policies/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: 'Free Account Content: For free or trial accounts, Company retains the rights outlined in Section 27a, including\n    the right to use content for AI training purposes, subject to applicable privacy laws.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: ProProfs Services incorporate artificial intelligence (AI), machine learning, natural language processing,\n    automated content generation, and autonomous AI\
  \ agents\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, crawler, or other automated means to access the Services except through\n    official APIs with proper authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://qualaroo.com\n"
source_yaml_url: https://artifacts.apis.io/qualaroo-com/ai-preferences/qualaroo-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Freejit's own page on 2026-11-10.
synthetic: false
tags:
- Feedback
- Surveys
- Marketing
- Customer Experience
- Artificial Intelligence
---
