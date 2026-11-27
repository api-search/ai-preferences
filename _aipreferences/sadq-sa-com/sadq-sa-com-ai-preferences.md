---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: استخدام وسائل آلية أو يدوية لانتهاك أي قيود وصول تقنية أو التحايل على أي تدابير تهدف إلى منع أو تقييد الوصول.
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
    x-probed: https://sadq-sa.com
  train_ai:
    stance: conditional
    text: استخدام الموقع لإنشاء أو تدريب أو اختبار أو تحسين أي خوارزميات تعلم آلي أو أنظمة ذكاء اصطناعي تحاكي وظائف الموقع.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sadq Holding Limited
provenance_date: '2026-11-10'
provider_name: Sadq Holding Limited
provider_slug: sadq-sa-com
slug: sadq-sa-com-ai-preferences
source_date: '2026-11-10'
source_filename: sadq-sa-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sadq.sa/ar/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sadq Holding Limited\naid: sadq-sa-com\nurl: https://sadq.sa/ar/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: استخدام الموقع لإنشاء أو تدريب أو اختبار أو تحسين أي خوارزميات تعلم آلي أو أنظمة ذكاء اصطناعي تحاكي وظائف\n    الموقع.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: استخدام وسائل آلية أو يدوية لانتهاك أي قيود وصول تقنية أو التحايل على أي تدابير تهدف إلى منع أو تقييد الوصول.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sadq-sa.com\n"
source_yaml_url: https://artifacts.apis.io/sadq-sa-com/ai-preferences/sadq-sa-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sadq Holding Limited's own page on 2026-11-10.
synthetic: false
tags:
- Company
---
