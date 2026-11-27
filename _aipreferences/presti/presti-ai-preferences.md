---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems or bots to scrape the Solution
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
    llms_txt_url: https://cdn.prod.website-files.com/69a91c9a68fd25dc91b9ed09/6a85a12c98b06b21c55578a6_llms.txt
    x-probed: https://presti.ai
  train_ai:
    stance: prohibited
    text: Third-Party Providers do not use Client Input or Output to train their models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Presti
provenance_date: '2026-11-10'
provider_name: Presti
provider_slug: presti
slug: presti-ai-preferences
source_date: '2026-11-10'
source_filename: presti-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.presti.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Presti\naid: presti\nurl: https://www.presti.ai/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Third-Party Providers do not use Client Input or Output to train their models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems or bots to scrape the Solution\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/69a91c9a68fd25dc91b9ed09/6a85a12c98b06b21c55578a6_llms.txt\n\
  \  x-probed: https://presti.ai\n"
source_yaml_url: https://artifacts.apis.io/presti/ai-preferences/presti-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Presti's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Applicative Saas
- Artificial Intelligence
- Generative AI
- E-Commerce
- Product Photography
- Image Generation
- Video Generation
- Retail
---
