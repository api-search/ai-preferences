---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: via automated means, including by crawling, scraping, caching or otherwise
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer acknowledges that the Platform is provided by using artificial intelligence tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://botika.com/llms.txt
    x-probed: https://botika.com
  train_ai:
    stance: conditional
    text: for the purpose of developing, maintaining, marketing and providing the Platform
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Botika
provenance_date: '2026-11-09'
provider_name: Botika
provider_slug: botika
slug: botika-ai-preferences
source_date: '2026-11-09'
source_filename: botika-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botika.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Botika\naid: botika\nurl: https://botika.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: for the purpose of developing, maintaining, marketing and providing the Platform\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer acknowledges that the Platform is provided by using artificial intelligence tools.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: via automated means, including by crawling, scraping, caching or otherwise\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://botika.com/llms.txt\n  x-probed: https://botika.com\n"
source_yaml_url: https://artifacts.apis.io/botika/ai-preferences/botika-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Botika's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Fashion
- E-Commerce
- Photography
- Computer Vision
- Retail
---
