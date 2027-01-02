---
api_specs:
- filename: wiktionary-definition-api-openapi.yml
  format: yaml
  label: Wiktionary Definition API
  slug: wiktionary-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-definition-api-openapi.yml
- filename: wiktionary-expandtemplates-api-openapi.yml
  format: yaml
  label: Wiktionary ExpandTemplates API
  slug: wiktionary-expandtemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-expandtemplates-api-openapi.yml
- filename: wiktionary-file-api-openapi.yml
  format: yaml
  label: Wiktionary File API
  slug: wiktionary-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-file-api-openapi.yml
- filename: wiktionary-history-api-openapi.yml
  format: yaml
  label: Wiktionary History API
  slug: wiktionary-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-history-api-openapi.yml
- filename: wiktionary-page-api-openapi.yml
  format: yaml
  label: Wiktionary Page API
  slug: wiktionary-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-api-openapi.yml
- filename: wiktionary-parse-api-openapi.yml
  format: yaml
  label: Wiktionary Parse API
  slug: wiktionary-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-parse-api-openapi.yml
- filename: wiktionary-query-api-openapi.yml
  format: yaml
  label: Wiktionary Query API
  slug: wiktionary-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-query-api-openapi.yml
- filename: wiktionary-search-api-openapi.yml
  format: yaml
  label: Wiktionary Search API
  slug: wiktionary-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-search-api-openapi.yml
- filename: wiktionary-transform-api-openapi.yml
  format: yaml
  label: Wiktionary Transform API
  slug: wiktionary-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transform-api-openapi.yml
- filename: wiktionary-citation-api-openapi.yml
  format: yaml
  label: Wiktionary Citation API
  slug: wiktionary-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-citation-api-openapi.yml
- filename: wiktionary-math-api-openapi.yml
  format: yaml
  label: Wiktionary Math API
  slug: wiktionary-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-math-api-openapi.yml
- filename: wiktionary-mobile-api-openapi.yml
  format: yaml
  label: Wiktionary Mobile API
  slug: wiktionary-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-mobile-api-openapi.yml
- filename: wiktionary-offline-api-openapi.yml
  format: yaml
  label: Wiktionary Offline API
  slug: wiktionary-offline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-offline-api-openapi.yml
- filename: wiktionary-reading-lists-api-openapi.yml
  format: yaml
  label: Wiktionary Reading lists API
  slug: wiktionary-reading-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-reading-lists-api-openapi.yml
- filename: wiktionary-transforms-api-openapi.yml
  format: yaml
  label: Wiktionary Transforms API
  slug: wiktionary-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transforms-api-openapi.yml
- filename: wiktionary-open-search-api-openapi.yml
  format: yaml
  label: Wiktionary Open Search API
  slug: wiktionary-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-open-search-api-openapi.yml
- filename: wiktionary-page-content-api-openapi.yml
  format: yaml
  label: Wiktionary Page Content API
  slug: wiktionary-page-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-content-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate acceptable usage policies where available, or have not been approved by the Wikimedia community;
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
    x-probed: https://en.wiktionary.org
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
name: Wiktionary
provenance_date: '2026-11-10'
provider_name: Wiktionary
provider_slug: wiktionary
slug: wiktionary-ai-preferences
source_date: '2026-11-10'
source_filename: wiktionary-ai-preferences.yml
source_heading: AI Preferences
source_page: https://foundation.wikimedia.org/wiki/Terms_of_Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wiktionary\naid: wiktionary\nurl: https://foundation.wikimedia.org/wiki/Terms_of_Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate\n    acceptable usage policies where available, or have not been approved by the Wikimedia community;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://en.wiktionary.org\n"
source_yaml_url: https://artifacts.apis.io/wiktionary/ai-preferences/wiktionary-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wiktionary's own page on 2026-11-10.
synthetic: false
tags:
- Dictionaries
- Open Source
- Wikimedia
- Media Wiki
- Linguistics
- Open Data
- Public APIs
---
