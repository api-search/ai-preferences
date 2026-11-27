---
api_specs:
- filename: docsmint-com-admin-api-openapi.yml
  format: yaml
  label: docsmint-com Admin API
  slug: docsmint-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-admin-api-openapi.yml
- filename: docsmint-com-attachments-api-openapi.yml
  format: yaml
  label: docsmint-com Attachments API
  slug: docsmint-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-attachments-api-openapi.yml
- filename: docsmint-com-auth-api-openapi.yml
  format: yaml
  label: docsmint-com Auth API
  slug: docsmint-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-auth-api-openapi.yml
- filename: docsmint-com-categories-api-openapi.yml
  format: yaml
  label: docsmint-com Categories API
  slug: docsmint-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-categories-api-openapi.yml
- filename: docsmint-com-csrf-token-api-openapi.yml
  format: yaml
  label: docsmint-com Csrf Token API
  slug: docsmint-com-csrf-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-csrf-token-api-openapi.yml
- filename: docsmint-com-documents-api-openapi.yml
  format: yaml
  label: docsmint-com Documents API
  slug: docsmint-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-documents-api-openapi.yml
- filename: docsmint-com-folders-api-openapi.yml
  format: yaml
  label: docsmint-com Folders API
  slug: docsmint-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-folders-api-openapi.yml
- filename: docsmint-com-graph-api-openapi.yml
  format: yaml
  label: docsmint-com Graph API
  slug: docsmint-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-graph-api-openapi.yml
- filename: docsmint-com-health-api-openapi.yml
  format: yaml
  label: docsmint-com Health API
  slug: docsmint-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-health-api-openapi.yml
- filename: docsmint-com-keys-api-openapi.yml
  format: yaml
  label: docsmint-com Keys API
  slug: docsmint-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-keys-api-openapi.yml
- filename: docsmint-com-plugins-api-openapi.yml
  format: yaml
  label: docsmint-com Plugins API
  slug: docsmint-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-plugins-api-openapi.yml
- filename: docsmint-com-search-api-openapi.yml
  format: yaml
  label: docsmint-com Search API
  slug: docsmint-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-search-api-openapi.yml
- filename: docsmint-com-share-api-openapi.yml
  format: yaml
  label: docsmint-com Share API
  slug: docsmint-com-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-share-api-openapi.yml
- filename: docsmint-com-tags-api-openapi.yml
  format: yaml
  label: docsmint-com Tags API
  slug: docsmint-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-tags-api-openapi.yml
- filename: docsmint-com-trash-api-openapi.yml
  format: yaml
  label: docsmint-com Trash API
  slug: docsmint-com-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-trash-api-openapi.yml
- filename: docsmint-com-webhooks-api-openapi.yml
  format: yaml
  label: docsmint-com Webhooks API
  slug: docsmint-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docsmint-com/openapi/docsmint-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not use the Service to break the law; violate privacy, confidentiality, intellectual-property, or other rights; distribute malware; bypass security or limits; interfere with other users; scrape or access the Service without permission; impersonate others; or generate, store, or distribute unlawful or abusive material.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI is optional. When you invoke it, the relevant prompt, document text or snippets, images, audio, search query, and settings may be sent to the providers described under Subprocessors & DPA.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://docsmint.com/llms.txt
    x-probed: https://docsmint.com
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
name: docsmint-com
provenance_date: '2026-11-09'
provider_name: docsmint-com
provider_slug: docsmint-com
slug: docsmint-com-ai-preferences
source_date: '2026-11-09'
source_filename: docsmint-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docsmint.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: docsmint-com\naid: docsmint-com\nurl: https://docsmint.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI is optional. When you invoke it, the relevant prompt, document text or snippets, images, audio, search\n    query, and settings may be sent to the providers described under Subprocessors & DPA.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not use the Service to break the law; violate privacy, confidentiality, intellectual-property,\
  \ or other\n    rights; distribute malware; bypass security or limits; interfere with other users; scrape or access the Service\n    without permission; impersonate others; or generate, store, or distribute unlawful or abusive material.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://docsmint.com/llms.txt\n  x-probed: https://docsmint.com\n"
source_yaml_url: https://artifacts.apis.io/docsmint-com/ai-preferences/docsmint-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from docsmint-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Document Management
- Knowledge Base
- Software-as-a-Service
- Collaboration
---
