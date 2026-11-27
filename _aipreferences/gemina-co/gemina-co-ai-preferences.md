---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems to access the Services in a manner that exceeds reasonable usage or circumvents rate limits
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services utilize artificial intelligence (AI) and machine learning (ML) technologies to process your Content and generate Extracted Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.gemina.co/llms.txt
    x-probed: https://www.gemina.co
  train_ai:
    stance: prohibited
    text: We do not use your Content, Extracted Data, or Derived Data to train, fine-tune, or improve our AI or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: gemina-co
provenance_date: '2026-11-09'
provider_name: gemina-co
provider_slug: gemina-co
slug: gemina-co-ai-preferences
source_date: '2026-11-09'
source_filename: gemina-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gemina.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: gemina-co\naid: gemina-co\nurl: https://www.gemina.co/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content, Extracted Data, or Derived Data to train, fine-tune, or improve our AI or machine\n    learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services utilize artificial intelligence (AI) and machine learning (ML) technologies to process your\n    Content and generate Extracted Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated\
  \ systems to access the Services in a manner that exceeds reasonable usage or circumvents rate\n    limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.gemina.co/llms.txt\n  x-probed: https://www.gemina.co\n"
source_yaml_url: https://artifacts.apis.io/gemina-co/ai-preferences/gemina-co-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from gemina-co's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Document AI
- Extraction
- Search
- Analytics
- Chat
---
