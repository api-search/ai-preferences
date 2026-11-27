---
api_specs:
- filename: cherishedbook-com-auth-api-openapi.yml
  format: yaml
  label: Cherished Book Auth API
  slug: cherishedbook-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-auth-api-openapi.yml
- filename: cherishedbook-com-contributions-api-openapi.yml
  format: yaml
  label: Cherished Book Contributions API
  slug: cherishedbook-com-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-contributions-api-openapi.yml
- filename: cherishedbook-com-me-api-openapi.yml
  format: yaml
  label: Cherished Book Me API
  slug: cherishedbook-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-me-api-openapi.yml
- filename: cherishedbook-com-memorials-api-openapi.yml
  format: yaml
  label: Cherished Book Memorials API
  slug: cherishedbook-com-memorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-memorials-api-openapi.yml
- filename: cherishedbook-com-organization-api-openapi.yml
  format: yaml
  label: Cherished Book Organization API
  slug: cherishedbook-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-organization-api-openapi.yml
- filename: cherishedbook-com-owners-api-openapi.yml
  format: yaml
  label: Cherished Book Owners API
  slug: cherishedbook-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-owners-api-openapi.yml
- filename: cherishedbook-com-ping-api-openapi.yml
  format: yaml
  label: Cherished Book Ping API
  slug: cherishedbook-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-ping-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An app you connect for yourself can create memorials, edit their wording and settings, add a photo, and read and moderate the tributes people leave. It cannot email anyone, see memorials belonging to anyone else, publish anything our safety check has refused, or change your account.
  agent_onboarding:
    stance: conditional
    text: You can connect an AI assistant, or your own software, and let it create and look after memorials for you. This is optional.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Our own AI runs on our servers and your content is not sent to anyone else. If you connect an assistant that runs on another company's systems, that company's terms and privacy policy apply to what it reads on your behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cherishedbook.com/llms.txt
    x-probed: https://www.cherishedbook.com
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
name: Cherished Book
provenance_date: '2026-11-09'
provider_name: Cherished Book
provider_slug: cherishedbook-com
slug: cherishedbook-com-ai-preferences
source_date: '2026-11-09'
source_filename: cherishedbook-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cherishedbook.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cherished Book\naid: cherishedbook-com\nurl: https://www.cherishedbook.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Our own AI runs on our servers and your content is not sent to anyone else. If you connect an assistant\n    that runs on another company's systems, that company's terms and privacy policy apply to what it reads on your\n    behalf.\nagent_onboarding:\n  stance: conditional\n  text: You can connect an AI assistant, or your own software, and let it create and look after\
  \ memorials for you.\n    This is optional.\nagent_actions:\n  stance: conditional\n  text: An app you connect for yourself can create memorials, edit their wording and settings, add a photo, and\n    read and moderate the tributes people leave. It cannot email anyone, see memorials belonging to anyone else,\n    publish anything our safety check has refused, or change your account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cherishedbook.com/llms.txt\n  x-probed: https://www.cherishedbook.com\n"
source_yaml_url: https://artifacts.apis.io/cherishedbook-com/ai-preferences/cherishedbook-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Cherished Book's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Memorials
- Online Memorials
- Funeral Services
- Grief Support
- Consumer
- MCP
- AI Agents
---
