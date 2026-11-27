---
api_specs:
- filename: assinafy-com-br-accounts-api-openapi.yml
  format: yaml
  label: Assinafy Accounts API
  slug: assinafy-com-br-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-accounts-api-openapi.yml
- filename: assinafy-com-br-assignments-api-openapi.yml
  format: yaml
  label: Assinafy Assignments API
  slug: assinafy-com-br-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-assignments-api-openapi.yml
- filename: assinafy-com-br-authentication-api-openapi.yml
  format: yaml
  label: Assinafy Authentication API
  slug: assinafy-com-br-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-authentication-api-openapi.yml
- filename: assinafy-com-br-contracts-api-openapi.yml
  format: yaml
  label: Assinafy Contracts API
  slug: assinafy-com-br-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-contracts-api-openapi.yml
- filename: assinafy-com-br-documents-api-openapi.yml
  format: yaml
  label: Assinafy Documents API
  slug: assinafy-com-br-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-documents-api-openapi.yml
- filename: assinafy-com-br-fields-api-openapi.yml
  format: yaml
  label: Assinafy Fields API
  slug: assinafy-com-br-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-fields-api-openapi.yml
- filename: assinafy-com-br-oauth-api-openapi.yml
  format: yaml
  label: Assinafy OAuth API
  slug: assinafy-com-br-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-oauth-api-openapi.yml
- filename: assinafy-com-br-signers-api-openapi.yml
  format: yaml
  label: Assinafy Signers API
  slug: assinafy-com-br-signers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-signers-api-openapi.yml
- filename: assinafy-com-br-signing-api-openapi.yml
  format: yaml
  label: Assinafy Signing API
  slug: assinafy-com-br-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-signing-api-openapi.yml
- filename: assinafy-com-br-tags-api-openapi.yml
  format: yaml
  label: Assinafy Tags API
  slug: assinafy-com-br-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-tags-api-openapi.yml
- filename: assinafy-com-br-templates-api-openapi.yml
  format: yaml
  label: Assinafy Templates API
  slug: assinafy-com-br-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-templates-api-openapi.yml
- filename: assinafy-com-br-users-api-openapi.yml
  format: yaml
  label: Assinafy Users API
  slug: assinafy-com-br-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-users-api-openapi.yml
- filename: assinafy-com-br-webhook-payloads-api-openapi.yml
  format: yaml
  label: Assinafy Webhook Payloads API
  slug: assinafy-com-br-webhook-payloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-webhook-payloads-api-openapi.yml
- filename: assinafy-com-br-webhooks-api-openapi.yml
  format: yaml
  label: Assinafy Webhooks API
  slug: assinafy-com-br-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-webhooks-api-openapi.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.assinafy.com.br/llms.txt
    x-probed: https://assinafy.com.br
  train_ai:
    stance: prohibited
    text: Dados recebidos das APIs do Google não são vendidos, usados para publicidade, usados para determinar elegibilidade de crédito nem usados para treinar modelos de inteligência artificial de finalidade geral.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Assinafy
provenance_date: '2026-11-09'
provider_name: Assinafy
provider_slug: assinafy-com-br
slug: assinafy-com-br-ai-preferences
source_date: '2026-11-09'
source_filename: assinafy-com-br-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.assinafy.com.br/termos-de-uso
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Assinafy\naid: assinafy-com-br\nurl: https://www.assinafy.com.br/termos-de-uso\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Dados recebidos das APIs do Google não são vendidos, usados para publicidade, usados para determinar elegibilidade\n    de crédito nem usados para treinar modelos de inteligência artificial de finalidade geral.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.assinafy.com.br/llms.txt\n  x-probed: https://assinafy.com.br\n"
source_yaml_url: https://artifacts.apis.io/assinafy-com-br/ai-preferences/assinafy-com-br-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Assinafy's own page on 2026-11-09.
synthetic: false
tags:
- E-Signature
- Document Management
- Brazil
- Free
---
