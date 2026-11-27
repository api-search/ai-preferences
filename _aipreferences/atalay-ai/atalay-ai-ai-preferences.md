---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: bot, script veya otomatik araçlarla kötüye kullanımda bulunmayacağınız
  agent_onboarding:
    stance: prohibited
    text: Sistematik veri çekme, scraping, bot, otomatik hesap oluşturma veya servisi aşırı yükleme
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
    llms_txt_url: https://atalay.ai/llms.txt
    x-probed: https://atalay.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atalay AI
provenance_date: '2026-11-09'
provider_name: Atalay AI
provider_slug: atalay-ai
slug: atalay-ai-ai-preferences
source_date: '2026-11-09'
source_filename: atalay-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.atalay.ai/kullanim-kosullari
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atalay AI\naid: atalay-ai\nurl: https://app.atalay.ai/kullanim-kosullari\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Sistematik veri çekme, scraping, bot, otomatik hesap oluşturma veya servisi aşırı yükleme\nagent_actions:\n  stance: prohibited\n  text: bot, script veya otomatik araçlarla kötüye kullanımda bulunmayacağınız\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://atalay.ai/llms.txt\n  x-probed: https://atalay.ai\n"
source_yaml_url: https://artifacts.apis.io/atalay-ai/ai-preferences/atalay-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Atalay AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Business
- Software-as-a-Service
- Turkish
---
