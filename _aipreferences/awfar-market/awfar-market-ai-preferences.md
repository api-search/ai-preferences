---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: تحظر Awfar صراحةً نشر الأنظمة الآلية — بما في ذلك زواحف الويب (Crawlers)، أو أدوات الكشط (Scrapers)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: أطر التوليد المعزز بالاسترجاع (RAG)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://solutions.awfar.com
  train_ai:
    stance: prohibited
    text: إن استخدام أي بيانات مستمدة من النظام البيئي لشركة Awfar لأغراض تدريب أو اختبار أو ضبط أو التحقق من نماذج الذكاء الاصطناعي
  train_genai:
    stance: prohibited
    text: بما في ذلك نماذج اللغات الكبيرة (LLMs)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Awfar Market
provenance_date: '2026-11-09'
provider_name: Awfar Market
provider_slug: awfar-market
slug: awfar-market-ai-preferences
source_date: '2026-11-09'
source_filename: awfar-market-ai-preferences.yml
source_heading: AI Preferences
source_page: https://solutions.awfar.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Awfar Market\naid: awfar-market\nurl: https://solutions.awfar.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: إن استخدام أي بيانات مستمدة من النظام البيئي لشركة Awfar لأغراض تدريب أو اختبار أو ضبط أو التحقق من نماذج\n    الذكاء الاصطناعي\ntrain_genai:\n  stance: prohibited\n  text: بما في ذلك نماذج اللغات الكبيرة (LLMs)\nai_use:\n  stance: prohibited\n  text: أطر التوليد المعزز بالاسترجاع (RAG)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: تحظر Awfar صراحةً نشر الأنظمة الآلية — بما في ذلك زواحف الويب (Crawlers)، أو أدوات الكشط\
  \ (Scrapers)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://solutions.awfar.com\n"
source_yaml_url: https://artifacts.apis.io/awfar-market/ai-preferences/awfar-market-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Awfar Market's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Conversational Commerce
- Customer Engagement
- Chat Center
- Call Center
- Commerce
- Delivery
- AI Agents
- Egypt
- Saudi Arabia
- MENA
---
