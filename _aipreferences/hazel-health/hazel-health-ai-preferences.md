---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or extract data , including using any manual or automated means (bots, spiders, scrapers, or similar tools) to harvest, monitor, copy, or collect information or content from the Platform without Hazel Health’s consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: We may use automated systems and AI-enabled tools to operate, provide, enhance, secure, and improve the Platform and our services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.hazel.co
  train_ai:
    stance: prohibited
    text: Use the Platform to build, train, or improve a competing product or service , including by extracting or compiling Platform content or data for that purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hazel Health
provenance_date: '2026-11-09'
provider_name: Hazel Health
provider_slug: hazel-health
slug: hazel-health-ai-preferences
source_date: '2026-11-09'
source_filename: hazel-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hazel.co/pages/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hazel Health\naid: hazel-health\nurl: https://www.hazel.co/pages/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Platform to build, train, or improve a competing product or service , including by extracting or\n    compiling Platform content or data for that purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: We may use automated systems and AI-enabled tools to operate, provide, enhance, secure, and improve the\n    Platform and our services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ prohibited\n  text: Scrape or extract data , including using any manual or automated means (bots, spiders, scrapers, or similar\n    tools) to harvest, monitor, copy, or collect information or content from the Platform without Hazel Health’s\n    consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hazel.co\n"
source_yaml_url: https://artifacts.apis.io/hazel-health/ai-preferences/hazel-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hazel Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Telehealth
- Mental Health
- Behavioral Health
- K-12 Education
- Digital Health
- Virtual Care
---
