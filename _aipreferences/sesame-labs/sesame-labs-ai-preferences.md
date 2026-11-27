---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, webcrawler, scraper, deep link or similar automated extraction or data gathering mechanism, program or tool to access, copy or monitor the Service or any portion thereof without Sesame Labs' prior written consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service uses AI algorithms to learn from your website, ad accounts, and social media, and to generate its output.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.usenotch.ai
  train_ai:
    stance: conditional
    text: refining algorithms, and training the artificial intelligence systems and machine learning algorithms solely in connection with providing the Service to you
  train_genai:
    stance: conditional
    text: Sesame Labs shall not use TikTok Data to train general-purpose AI foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sesame Labs
provenance_date: '2026-11-10'
provider_name: Sesame Labs
provider_slug: sesame-labs
slug: sesame-labs-ai-preferences
source_date: '2026-11-10'
source_filename: sesame-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usenotch.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sesame Labs\naid: sesame-labs\nurl: https://www.usenotch.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: refining algorithms, and training the artificial intelligence systems and machine learning algorithms solely\n    in connection with providing the Service to you\ntrain_genai:\n  stance: conditional\n  text: Sesame Labs shall not use TikTok Data to train general-purpose AI foundation models.\nai_use:\n  stance: allowed\n  text: The Service uses AI algorithms to learn from your website, ad accounts, and social media, and to generate\n    its output.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, webcrawler, scraper, deep link or similar automated extraction or data gathering\n    mechanism, program or tool to access, copy or monitor the Service or any portion thereof without Sesame Labs'\n    prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.usenotch.ai\n"
source_yaml_url: https://artifacts.apis.io/sesame-labs/ai-preferences/sesame-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Sesame Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Advertising
- Video
- Marketing
- Generative AI
- MCP
- Agents
---
