---
api_specs:
- filename: sadq-holding-limited-archiving-delegations-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Archiving & Delegations API
  slug: sadq-holding-limited-archiving-delegations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-archiving-delegations-api-openapi.yml
- filename: sadq-holding-limited-authentication-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Authentication API
  slug: sadq-holding-limited-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-authentication-api-openapi.yml
- filename: sadq-holding-limited-configuration-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Configuration API
  slug: sadq-holding-limited-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-configuration-api-openapi.yml
- filename: sadq-holding-limited-documents-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Documents API
  slug: sadq-holding-limited-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-documents-api-openapi.yml
- filename: sadq-holding-limited-envelopes-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Envelopes API
  slug: sadq-holding-limited-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-envelopes-api-openapi.yml
- filename: sadq-holding-limited-invitations-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Invitations API
  slug: sadq-holding-limited-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-invitations-api-openapi.yml
- filename: sadq-holding-limited-kyb-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited KYB API
  slug: sadq-holding-limited-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-kyb-api-openapi.yml
- filename: sadq-holding-limited-reports-requests-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Reports & Requests API
  slug: sadq-holding-limited-reports-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-reports-requests-api-openapi.yml
- filename: sadq-holding-limited-sign-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Sign API
  slug: sadq-holding-limited-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-sign-api-openapi.yml
- filename: sadq-holding-limited-templates-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Templates API
  slug: sadq-holding-limited-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-templates-api-openapi.yml
- filename: sadq-holding-limited-users-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Users API
  slug: sadq-holding-limited-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-users-api-openapi.yml
- filename: sadq-holding-limited-webhooks-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Webhooks API
  slug: sadq-holding-limited-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-webhooks-api-openapi.yml
- filename: sadq-holding-limited-workflows-api-openapi.yml
  format: yaml
  label: Sadq Holding Limited Workflows API
  slug: sadq-holding-limited-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-workflows-api-openapi.yml
- filename: sadq-holding-limited-e-sign-api-openapi.yml
  format: yaml
  label: Sadq e Sign API
  slug: sadq-holding-limited-e-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sadq-holding-limited/openapi/sadq-holding-limited-e-sign-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: تعديل أو نسخ أو كشط أو حذف أو عرض أو توزيع أو نشر أو ترخيص أو بيع أو تأجير أي مواد أو محتوى على المنصة/صادق/الموقع الإلكتروني بدون موافقة كتابية مسبقة.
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
    x-probed: https://sadq.sa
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
name: Sadq
provenance_date: '2026-11-10'
provider_name: Sadq
provider_slug: sadq-holding-limited
slug: sadq-holding-limited-ai-preferences
source_date: '2026-11-10'
source_filename: sadq-holding-limited-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sadq.sa/ar/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sadq\naid: sadq-holding-limited\nurl: https://sadq.sa/ar/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: استخدام الموقع لإنشاء أو تدريب أو اختبار أو تحسين أي خوارزميات تعلم آلي أو أنظمة ذكاء اصطناعي تحاكي وظائف\n    الموقع.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: تعديل أو نسخ أو كشط أو حذف أو عرض أو توزيع أو نشر أو ترخيص أو بيع أو تأجير أي مواد أو محتوى على المنصة/صادق/الموقع\n    الإلكتروني بدون موافقة كتابية مسبقة.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sadq.sa\n"
source_yaml_url: https://artifacts.apis.io/sadq-holding-limited/ai-preferences/sadq-holding-limited-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sadq's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Signature
- Digital Signature
- Identity
- KYB
- Document Management
- Saudi Arabia
- Nafath
- Webhook
---
