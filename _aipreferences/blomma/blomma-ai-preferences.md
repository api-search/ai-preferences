---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots, scrapers, or automated systems to extract data, or Content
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
    x-probed: https://blomma.com
  train_ai:
    stance: allowed
    text: Develop, test, and improve features and underlying technology, including machine learning and large language models
  train_genai:
    stance: allowed
    text: Where Content is used to improve or train machine learning or large language models, we may apply privacy-enhancing technologies designed to remove personal identifiers before using such information
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blomma
provenance_date: '2026-11-09'
provider_name: Blomma
provider_slug: blomma
slug: blomma-ai-preferences
source_date: '2026-11-09'
source_filename: blomma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blomma.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blomma\naid: blomma\nurl: https://www.blomma.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Develop, test, and improve features and underlying technology, including machine learning and large language\n    models\ntrain_genai:\n  stance: allowed\n  text: Where Content is used to improve or train machine learning or large language models, we may apply privacy-enhancing\n    technologies designed to remove personal identifiers before using such information\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Use bots, scrapers, or automated systems to extract data, or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blomma.com\n"
source_yaml_url: https://artifacts.apis.io/blomma/ai-preferences/blomma-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Blomma's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Career Coaching
- Artificial Intelligence
- Coaching
- Professional Development
- Emotional Intelligence
- Productivity
- Consumer Applications
- Human Resources
---
