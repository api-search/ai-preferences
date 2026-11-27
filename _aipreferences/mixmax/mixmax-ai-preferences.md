---
api_specs:
- filename: mixmax-contact-groups-api-openapi.yml
  format: yaml
  label: Mixmax Contact Groups API
  slug: mixmax-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-contact-groups-api-openapi.yml
- filename: mixmax-contacts-api-openapi.yml
  format: yaml
  label: Mixmax Contacts API
  slug: mixmax-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-contacts-api-openapi.yml
- filename: mixmax-file-requests-api-openapi.yml
  format: yaml
  label: Mixmax File Requests API
  slug: mixmax-file-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-file-requests-api-openapi.yml
- filename: mixmax-meetings-api-openapi.yml
  format: yaml
  label: Mixmax Meetings API
  slug: mixmax-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-meetings-api-openapi.yml
- filename: mixmax-sequences-api-openapi.yml
  format: yaml
  label: Mixmax Sequences API
  slug: mixmax-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-sequences-api-openapi.yml
- filename: mixmax-snippet-tags-api-openapi.yml
  format: yaml
  label: Mixmax Snippet Tags API
  slug: mixmax-snippet-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixmax/openapi/mixmax-snippet-tags-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);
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
    llms_txt_url: https://www.mixmax.com/llms.txt
    x-probed: https://www.mixmax.com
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
name: Mixmax
provenance_date: '2026-11-10'
provider_name: Mixmax
provider_slug: mixmax
slug: mixmax-ai-preferences
source_date: '2026-11-10'
source_filename: mixmax-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mixmax.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mixmax\naid: mixmax\nurl: https://www.mixmax.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.mixmax.com/llms.txt\n  x-probed: https://www.mixmax.com\n"
source_yaml_url: https://artifacts.apis.io/mixmax/ai-preferences/mixmax-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Mixmax's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Software-as-a-Service
- MCP
- Agents
- Webhook
- OAuth
- Sales Engagement
- Email
- Sales
- CRM
- Productivity
- Meetings
- Sequences
- Authentication
---
