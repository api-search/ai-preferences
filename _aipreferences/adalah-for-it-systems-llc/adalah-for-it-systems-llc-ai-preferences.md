---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: يمنع منعًا باتًا وبدون أي استثناء وأيًا كان الغرض استخدام قانونية بطريقة غير بشرية
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: يهدف قانونية AI لمساعدة المستخدم في الإجابة على الأسئلة القانونية بناءً على النصوص والمصادر النظامية المتاحة في قانونية.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://qanoniah.com/llms.txt
    x-probed: https://qanoniah.com
  train_ai:
    stance: conditional
    text: يقتصر تدريب النموذج على أسئلة الحسابات التجريبية، مع استبعاد أي بيانات شخصية أو حساسة من عمليات التدريب، ووفقًا للضوابط المعتمدة لحماية البيانات.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qanoniah
provenance_date: '2026-11-09'
provider_name: Qanoniah
provider_slug: adalah-for-it-systems-llc
slug: adalah-for-it-systems-llc-ai-preferences
source_date: '2026-11-09'
source_filename: adalah-for-it-systems-llc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://qanoniah.com/UsagePolicy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qanoniah\naid: adalah-for-it-systems-llc\nurl: https://qanoniah.com/UsagePolicy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: يقتصر تدريب النموذج على أسئلة الحسابات التجريبية، مع استبعاد أي بيانات شخصية أو حساسة من عمليات التدريب،\n    ووفقًا للضوابط المعتمدة لحماية البيانات.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: يهدف قانونية AI لمساعدة المستخدم في الإجابة على الأسئلة القانونية بناءً على النصوص والمصادر النظامية المتاحة\n    في قانونية.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: يمنع\
  \ منعًا باتًا وبدون أي استثناء وأيًا كان الغرض استخدام قانونية بطريقة غير بشرية\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://qanoniah.com/llms.txt\n  x-probed: https://qanoniah.com\n"
source_yaml_url: https://artifacts.apis.io/adalah-for-it-systems-llc/ai-preferences/adalah-for-it-systems-llc-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Qanoniah's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- Compliance
- Software-as-a-Service
- Saudi Arabia
---
