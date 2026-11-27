---
claim_count: 2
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
    text: The application may access Google Sheets, Gmail, Google Drive, and other Google Workspace data solely to provide user-requested features such as analytics, reporting, email management, integrations, and AI-powered workflows.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.insia.ai/llms.txt
    x-probed: https://insia.ai
  train_ai:
    stance: prohibited
    text: Google Workspace API data, including Gmail data, is not used to develop, improve, or train generalized artificial intelligence (AI) or machine learning (ML) models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: INSIA
provenance_date: '2026-11-09'
provider_name: INSIA
provider_slug: insia
slug: insia-ai-preferences
source_date: '2026-11-09'
source_filename: insia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.insia.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: INSIA\naid: insia\nurl: https://www.insia.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Google Workspace API data, including Gmail data, is not used to develop, improve, or train generalized artificial\n    intelligence (AI) or machine learning (ML) models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The application may access Google Sheets, Gmail, Google Drive, and other Google Workspace data solely to\n    provide user-requested features such as analytics, reporting, email management, integrations, and AI-powered\n\
  \    workflows.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.insia.ai/llms.txt\n  x-probed: https://insia.ai\n"
source_yaml_url: https://artifacts.apis.io/insia/ai-preferences/insia-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from INSIA's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Decision Intelligence
- Manufacturing
- Data Analytics
- Software-as-a-Service
---
