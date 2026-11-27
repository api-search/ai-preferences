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
    text: Dalam rangka penyediaan fitur analisis berbasis kecerdasan buatan dalam Aplikasi, Kami juga dapat membagikan data tertentu kepada penyedia teknologi kecerdasan buatan pihak ketiga yang bekerja untuk dan atas nama Kami
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://finku.id
  train_ai:
    stance: prohibited
    text: Penyedia tersebut tidak diperkenankan untuk menggunakan data tersebut untuk tujuan lain di luar penyediaan layanan kepada Kami
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Finku
provenance_date: '2026-11-09'
provider_name: Finku
provider_slug: finku
slug: finku-ai-preferences
source_date: '2026-11-09'
source_filename: finku-ai-preferences.yml
source_heading: AI Preferences
source_page: https://finku.id/id/terms-and-privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Finku\naid: finku\nurl: https://finku.id/id/terms-and-privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Penyedia tersebut tidak diperkenankan untuk menggunakan data tersebut untuk tujuan lain di luar penyediaan\n    layanan kepada Kami\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Dalam rangka penyediaan fitur analisis berbasis kecerdasan buatan dalam Aplikasi, Kami juga dapat membagikan\n    data tertentu kepada penyedia teknologi kecerdasan buatan pihak ketiga yang bekerja untuk dan atas nama Kami\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://finku.id\n"
source_yaml_url: https://artifacts.apis.io/finku/ai-preferences/finku-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Finku's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Personal Finance
- Fintech
- Budgeting
- Expense Tracking
- Money Management
- Financial Analytics
- AI Assistant
- Indonesia
- Consumer
---
