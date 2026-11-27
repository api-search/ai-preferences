---
api_specs:
- filename: discogs-database-api-openapi.yml
  format: yaml
  label: Discogs Database API
  slug: discogs-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-database-api-openapi.yml
- filename: discogs-image-api-openapi.yml
  format: yaml
  label: Discogs Image API
  slug: discogs-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-image-api-openapi.yml
- filename: discogs-inventory-management-api-openapi.yml
  format: yaml
  label: Discogs Inventory Management API
  slug: discogs-inventory-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-inventory-management-api-openapi.yml
- filename: discogs-marketplace-api-openapi.yml
  format: yaml
  label: Discogs Marketplace API
  slug: discogs-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-marketplace-api-openapi.yml
- filename: discogs-user-collection-api-openapi.yml
  format: yaml
  label: Discogs User Collection API
  slug: discogs-user-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-collection-api-openapi.yml
- filename: discogs-user-identity-api-openapi.yml
  format: yaml
  label: Discogs User Identity API
  slug: discogs-user-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-identity-api-openapi.yml
- filename: discogs-user-lists-api-openapi.yml
  format: yaml
  label: Discogs User Lists API
  slug: discogs-user-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-lists-api-openapi.yml
- filename: discogs-user-wantlist-api-openapi.yml
  format: yaml
  label: Discogs User Wantlist API
  slug: discogs-user-wantlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-wantlist-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use or attempt to use automated systems designed to access, analyze, or scrape Our online properties or applications, including Our API and/or the Content, in a way that is inconsistent with these TOU, unless expressly authorized in writing by Us.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.discogs.com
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
name: Discogs
provenance_date: '2026-11-09'
provider_name: Discogs
provider_slug: discogs
slug: discogs-ai-preferences
source_date: '2026-11-09'
source_filename: discogs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Discogs\naid: discogs\nurl: https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use or attempt to use automated systems designed to access, analyze, or scrape Our online properties or\n    applications, including Our API and/or the Content, in a way that is inconsistent with these TOU, unless expressly\n    authorized in writing\
  \ by Us.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.discogs.com\n"
source_yaml_url: https://artifacts.apis.io/discogs/ai-preferences/discogs-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Discogs's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Marketplace
- Catalog
- Community
- Vinyl
- Public APIs
---
