---
api_specs:
- filename: certdesk-dev-certificate-api-openapi.yml
  format: yaml
  label: certdesk-dev Certificate API
  slug: certdesk-dev-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-certificate-api-openapi.yml
- filename: certdesk-dev-dns-api-openapi.yml
  format: yaml
  label: certdesk-dev Dns API
  slug: certdesk-dev-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-dns-api-openapi.yml
- filename: certdesk-dev-dns-info-api-openapi.yml
  format: yaml
  label: certdesk-dev Dns Info API
  slug: certdesk-dev-dns-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-dns-info-api-openapi.yml
- filename: certdesk-dev-expiry-api-openapi.yml
  format: yaml
  label: certdesk-dev Expiry API
  slug: certdesk-dev-expiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-expiry-api-openapi.yml
- filename: certdesk-dev-explain-api-openapi.yml
  format: yaml
  label: certdesk-dev Explain API
  slug: certdesk-dev-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-explain-api-openapi.yml
- filename: certdesk-dev-security-api-openapi.yml
  format: yaml
  label: certdesk-dev Security API
  slug: certdesk-dev-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-security-api-openapi.yml
- filename: certdesk-dev-watch-api-openapi.yml
  format: yaml
  label: certdesk-dev Watch API
  slug: certdesk-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certdesk-dev/openapi/certdesk-dev-watch-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: API 키 없이 제5조의 한도 안에서 쓸 수 있습니다.
  agent_onboarding:
    stance: conditional
    text: 스크립트나 AI 에이전트로 구독( POST /api/v1/watch , MCP watch_expiry )을 신청할 때는 이용자 본인이 쓰겠다고 밝힌 주소만 넣어야 합니다.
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
    llms_txt_url: https://certdesk.dev/llms.txt
    x-probed: https://certdesk.dev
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
name: certdesk-dev
provenance_date: '2026-11-09'
provider_name: certdesk-dev
provider_slug: certdesk-dev
slug: certdesk-dev-ai-preferences
source_date: '2026-11-09'
source_filename: certdesk-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://certdesk.dev/ko/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: certdesk-dev\naid: certdesk-dev\nurl: https://certdesk.dev/ko/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: 스크립트나 AI 에이전트로 구독( POST /api/v1/watch , MCP watch_expiry )을 신청할 때는 이용자 본인이 쓰겠다고 밝힌 주소만 넣어야 합니다.\nagent_actions:\n  stance: allowed\n  text: API 키 없이 제5조의 한도 안에서 쓸 수 있습니다.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://certdesk.dev/llms.txt\n\
  \  x-probed: https://certdesk.dev\n"
source_yaml_url: https://artifacts.apis.io/certdesk-dev/ai-preferences/certdesk-dev-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from certdesk-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
