---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: copy, scrape, harvest, crawl, reverse engineer, decompile, or use automated means to access the Service except as expressly permitted by Cantina or Applicable Law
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
    llms_txt_url: null
    x-probed: https://cantina.com
  train_ai:
    stance: conditional
    text: To the extent permitted by Applicable Law and consistent with our Privacy Policy and any controls we provide
  train_genai:
    stance: conditional
    text: to analyze and use User Content, Generated Content, and interactions with the Service to evaluate, develop, train, test, secure, and improve the Service, Bots, models, safety systems, and related products.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cantina AI
provenance_date: '2026-11-09'
provider_name: Cantina AI
provider_slug: cantina-ai
slug: cantina-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cantina-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cantina.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cantina AI\naid: cantina-ai\nurl: https://cantina.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To the extent permitted by Applicable Law and consistent with our Privacy Policy and any controls we provide\ntrain_genai:\n  stance: conditional\n  text: to analyze and use User Content, Generated Content, and interactions with the Service to evaluate, develop,\n    train, test, secure, and improve the Service, Bots, models, safety systems, and related products.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ conditional\n  text: copy, scrape, harvest, crawl, reverse engineer, decompile, or use automated means to access the Service\n    except as expressly permitted by Cantina or Applicable Law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cantina.com\n"
source_yaml_url: https://artifacts.apis.io/cantina-ai/ai-preferences/cantina-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Cantina AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Social
- Consumer
- AI Characters
- Video Generation
- Chatbots
- Generative AI
- Media and Entertainment
---
