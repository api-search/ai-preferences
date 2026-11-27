---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or harvest data without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: your content may be processed by automated systems and third-party AI providers to extract professional details and generate recommendations, documents, and insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aiesphere.com/llms.txt
    x-probed: https://aiesphere.com
  train_ai:
    stance: conditional
    text: store, process, display, transform, and transmit it solely as needed to operate, secure, improve, and provide the Service to you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AiESphere
provenance_date: '2026-11-09'
provider_name: AiESphere
provider_slug: aiesphere-com
slug: aiesphere-com-ai-preferences
source_date: '2026-11-09'
source_filename: aiesphere-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aiesphere.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AiESphere\naid: aiesphere-com\nurl: https://aiesphere.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: store, process, display, transform, and transmit it solely as needed to operate, secure, improve, and provide\n    the Service to you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: your content may be processed by automated systems and third-party AI providers to extract professional\n    details and generate recommendations, documents, and insights.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: scrape or harvest data without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aiesphere.com/llms.txt\n  x-probed: https://aiesphere.com\n"
source_yaml_url: https://artifacts.apis.io/aiesphere-com/ai-preferences/aiesphere-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AiESphere's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Careers
- Education
- Platform
- India
---
