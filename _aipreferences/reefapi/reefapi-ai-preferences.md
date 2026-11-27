---
api_specs:
- filename: reefapi-classifieds-second-hand-api-openapi.yml
  format: yaml
  label: ReefAPI Classifieds & Second-hand API
  slug: reefapi-classifieds-second-hand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-classifieds-second-hand-api-openapi.yml
- filename: reefapi-developer-tools-api-openapi.yml
  format: yaml
  label: ReefAPI Developer Tools API
  slug: reefapi-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-developer-tools-api-openapi.yml
- filename: reefapi-e-commerce-marketplaces-api-openapi.yml
  format: yaml
  label: ReefAPI E-commerce & Marketplaces API
  slug: reefapi-e-commerce-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-e-commerce-marketplaces-api-openapi.yml
- filename: reefapi-finance-data-api-openapi.yml
  format: yaml
  label: ReefAPI Finance & Data API
  slug: reefapi-finance-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-finance-data-api-openapi.yml
- filename: reefapi-government-tenders-api-openapi.yml
  format: yaml
  label: ReefAPI Government & Tenders API
  slug: reefapi-government-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-government-tenders-api-openapi.yml
- filename: reefapi-jobs-hiring-api-openapi.yml
  format: yaml
  label: ReefAPI Jobs & Hiring API
  slug: reefapi-jobs-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-jobs-hiring-api-openapi.yml
- filename: reefapi-media-film-knowledge-api-openapi.yml
  format: yaml
  label: ReefAPI Media, Film & Knowledge API
  slug: reefapi-media-film-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-media-film-knowledge-api-openapi.yml
- filename: reefapi-other-api-openapi.yml
  format: yaml
  label: ReefAPI Other API
  slug: reefapi-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-other-api-openapi.yml
- filename: reefapi-real-estate-api-openapi.yml
  format: yaml
  label: ReefAPI Real Estate API
  slug: reefapi-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-real-estate-api-openapi.yml
- filename: reefapi-reputation-reviews-api-openapi.yml
  format: yaml
  label: ReefAPI Reputation & Reviews API
  slug: reefapi-reputation-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-reputation-reviews-api-openapi.yml
- filename: reefapi-search-seo-api-openapi.yml
  format: yaml
  label: ReefAPI Search & SEO API
  slug: reefapi-search-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-search-seo-api-openapi.yml
- filename: reefapi-social-media-api-openapi.yml
  format: yaml
  label: ReefAPI Social Media API
  slug: reefapi-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-social-media-api-openapi.yml
- filename: reefapi-travel-lodging-api-openapi.yml
  format: yaml
  label: ReefAPI Travel & Lodging API
  slug: reefapi-travel-lodging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-travel-lodging-api-openapi.yml
- filename: reefapi-utilities-ai-api-openapi.yml
  format: yaml
  label: ReefAPI Utilities & AI API
  slug: reefapi-utilities-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reefapi/openapi/reefapi-utilities-ai-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't attempt to circumvent authentication, rate limits, or credit metering; don't probe, scan, or stress the Service except your own account within posted limits.
  agent_onboarding:
    stance: conditional
    text: Signed-in users can use Reef AI
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://reefapi.com/llms.txt
    x-probed: https://www.reefapi.com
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
name: ReefAPI
provenance_date: '2026-11-10'
provider_name: ReefAPI
provider_slug: reefapi
slug: reefapi-ai-preferences
source_date: '2026-11-10'
source_filename: reefapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://reefapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ReefAPI\naid: reefapi\nurl: https://reefapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Signed-in users can use Reef AI\nagent_actions:\n  stance: prohibited\n  text: Don't attempt to circumvent authentication, rate limits, or credit metering; don't probe, scan, or stress\n    the Service except your own account within posted limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: https://reefapi.com/llms.txt\n  x-probed: https://www.reefapi.com\n"
source_yaml_url: https://artifacts.apis.io/reefapi/ai-preferences/reefapi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from ReefAPI's own page on 2026-11-10.
synthetic: false
tags:
- Web Data
- Data Aggregation
- Web Scraping
- SERP
- E-Commerce
- Social Media
- Real Estate
- Job
- Travel
- News
- Finance
- Reviews
- Company Intelligence
- MCP
- Agent-Native
- REST
- OpenAPI
- Llms.txt
- API Catalog
- Free Tier
- Credit
- Gateways
---
