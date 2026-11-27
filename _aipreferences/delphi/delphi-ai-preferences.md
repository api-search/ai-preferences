---
api_specs:
- filename: delphi-audience-api-openapi.yml
  format: yaml
  label: Delphi Audience API
  slug: delphi-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-audience-api-openapi.yml
- filename: delphi-clone-api-openapi.yml
  format: yaml
  label: Delphi Clone API
  slug: delphi-clone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-clone-api-openapi.yml
- filename: delphi-conversations-api-openapi.yml
  format: yaml
  label: Delphi Conversations API
  slug: delphi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-conversations-api-openapi.yml
- filename: delphi-questions-api-openapi.yml
  format: yaml
  label: Delphi Questions API
  slug: delphi-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-questions-api-openapi.yml
- filename: delphi-search-api-openapi.yml
  format: yaml
  label: Delphi Search API
  slug: delphi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-search-api-openapi.yml
- filename: delphi-tags-api-openapi.yml
  format: yaml
  label: Delphi Tags API
  slug: delphi-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-tags-api-openapi.yml
- filename: delphi-usage-api-openapi.yml
  format: yaml
  label: Delphi Usage API
  slug: delphi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-usage-api-openapi.yml
- filename: delphi-voice-api-openapi.yml
  format: yaml
  label: Delphi Voice API
  slug: delphi-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-voice-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) runs Maillist, Listserv, any form of auto-responder or "spam" on the Services, or any processes that run or are activated while you are not logged into the Services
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
    x-probed: https://delphi.ai
  train_ai:
    stance: prohibited
    text: (h) "crawls," "scrapes," or "spiders" any page, data, or portion of or relating to the Services or Content (through use of automated means) for any purposes, including without limitation, training of an artificial intelligence model;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Delphi
provenance_date: '2026-11-09'
provider_name: Delphi
provider_slug: delphi
slug: delphi-ai-preferences
source_date: '2026-11-09'
source_filename: delphi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.delphi.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Delphi\naid: delphi\nurl: https://www.delphi.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: (h) \"crawls,\" \"scrapes,\" or \"spiders\" any page, data, or portion of or relating to the Services or Content\n    (through use of automated means) for any purposes, including without limitation, training of an artificial intelligence\n    model;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (g) runs Maillist, Listserv, any\
  \ form of auto-responder or \"spam\" on the Services, or any processes that\n    run or are activated while you are not logged into the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://delphi.ai\n"
source_yaml_url: https://artifacts.apis.io/delphi/ai-preferences/delphi-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Delphi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Clones
- Digital Minds
- Conversational AI
- Voice
- Search
- RAG
- Knowledge Base
- Creator Economy
- Webhook
---
