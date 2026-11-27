---
api_specs:
- filename: statable-stats-api-bootstrap-api-openapi.yml
  format: yaml
  label: Statable Stats API Bootstrap API
  slug: statable-stats-api-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statable-stats-api/openapi/statable-stats-api-bootstrap-api-openapi.yml
- filename: statable-stats-api-keys-api-openapi.yml
  format: yaml
  label: Statable Stats API Keys API
  slug: statable-stats-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statable-stats-api/openapi/statable-stats-api-keys-api-openapi.yml
- filename: statable-stats-api-sites-api-openapi.yml
  format: yaml
  label: Statable Stats API Sites API
  slug: statable-stats-api-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statable-stats-api/openapi/statable-stats-api-sites-api-openapi.yml
- filename: statable-stats-api-stats-api-openapi.yml
  format: yaml
  label: Statable Stats API Stats API
  slug: statable-stats-api-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statable-stats-api/openapi/statable-stats-api-stats-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated system, including but not limited to scripts, bots, spiders, scrapers, or offline readers, to access or search the Website or the Services (except for search engines or browsers generally available to the public and approved by us).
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
    llms_txt_url: https://statable.com/llms.txt
    x-probed: https://statable.com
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
name: Statable Stats API
provenance_date: '2026-11-10'
provider_name: Statable Stats API
provider_slug: statable-stats-api
slug: statable-stats-api-ai-preferences
source_date: '2026-11-10'
source_filename: statable-stats-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://statable.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Statable Stats API\naid: statable-stats-api\nurl: https://statable.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated system, including but not limited to scripts, bots, spiders, scrapers, or offline readers,\n    to access or search the Website or the Services (except for search engines or browsers generally available to\n    the public and approved by us).\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://statable.com/llms.txt\n  x-probed: https://statable.com\n"
source_yaml_url: https://artifacts.apis.io/statable-stats-api/ai-preferences/statable-stats-api-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Statable Stats API's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Web Analytics
- Cookieless
- Privacy
- GDPR
- OpenAPI
- MCP
- Llms.txt
- EU-hosted
---
