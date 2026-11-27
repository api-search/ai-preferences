---
api_specs:
- filename: tmdb-account-api-openapi.yml
  format: yaml
  label: The Movie Database Account API
  slug: tmdb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-account-api-openapi.yml
- filename: tmdb-authentication-api-openapi.yml
  format: yaml
  label: The Movie Database Authentication API
  slug: tmdb-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-authentication-api-openapi.yml
- filename: tmdb-certification-api-openapi.yml
  format: yaml
  label: The Movie Database Certification API
  slug: tmdb-certification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-certification-api-openapi.yml
- filename: tmdb-collection-api-openapi.yml
  format: yaml
  label: The Movie Database Collection API
  slug: tmdb-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-collection-api-openapi.yml
- filename: tmdb-company-api-openapi.yml
  format: yaml
  label: The Movie Database Company API
  slug: tmdb-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-company-api-openapi.yml
- filename: tmdb-configuration-api-openapi.yml
  format: yaml
  label: The Movie Database Configuration API
  slug: tmdb-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-configuration-api-openapi.yml
- filename: tmdb-credit-api-openapi.yml
  format: yaml
  label: The Movie Database Credit API
  slug: tmdb-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-credit-api-openapi.yml
- filename: tmdb-discover-api-openapi.yml
  format: yaml
  label: The Movie Database Discover API
  slug: tmdb-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-discover-api-openapi.yml
- filename: tmdb-find-api-openapi.yml
  format: yaml
  label: The Movie Database Find API
  slug: tmdb-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-find-api-openapi.yml
- filename: tmdb-genre-api-openapi.yml
  format: yaml
  label: The Movie Database Genre API
  slug: tmdb-genre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-genre-api-openapi.yml
- filename: tmdb-guest-session-api-openapi.yml
  format: yaml
  label: The Movie Database Guest Session API
  slug: tmdb-guest-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-guest-session-api-openapi.yml
- filename: tmdb-keyword-api-openapi.yml
  format: yaml
  label: The Movie Database Keyword API
  slug: tmdb-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-keyword-api-openapi.yml
- filename: tmdb-list-api-openapi.yml
  format: yaml
  label: The Movie Database List API
  slug: tmdb-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-list-api-openapi.yml
- filename: tmdb-movie-api-openapi.yml
  format: yaml
  label: The Movie Database Movie API
  slug: tmdb-movie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-movie-api-openapi.yml
- filename: tmdb-network-api-openapi.yml
  format: yaml
  label: The Movie Database Network API
  slug: tmdb-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-network-api-openapi.yml
- filename: tmdb-person-api-openapi.yml
  format: yaml
  label: The Movie Database Person API
  slug: tmdb-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-person-api-openapi.yml
- filename: tmdb-review-api-openapi.yml
  format: yaml
  label: The Movie Database Review API
  slug: tmdb-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-review-api-openapi.yml
- filename: tmdb-search-api-openapi.yml
  format: yaml
  label: The Movie Database Search API
  slug: tmdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-search-api-openapi.yml
- filename: tmdb-trending-api-openapi.yml
  format: yaml
  label: The Movie Database Trending API
  slug: tmdb-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-trending-api-openapi.yml
- filename: tmdb-tv-api-openapi.yml
  format: yaml
  label: The Movie Database Tv API
  slug: tmdb-tv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-tv-api-openapi.yml
- filename: tmdb-watch-api-openapi.yml
  format: yaml
  label: The Movie Database Watch API
  slug: tmdb-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tmdb/openapi/tmdb-watch-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to cloak or conceal Your identity, or the identity of any website, program, service, application, or other product
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Using TMDB, the TMDB APIs, or TMDB Content on or in connection with a "destination" website, search engine, or interactive query-response system
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.themoviedb.org
  train_ai:
    stance: prohibited
    text: Use the TMDB APIs or TMDB Content in connection with, including for training, a machine learning (ML) or artificial intelligence (AI) based Application.
  train_genai:
    stance: conditional
    text: Training or validating a machine learning or artificial intelligence system (including large language models and Chatbots) using TMDB content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: The Movie Database
provenance_date: '2026-11-10'
provider_name: The Movie Database (TMDB)
provider_slug: tmdb
slug: tmdb-ai-preferences
source_date: '2026-11-10'
source_filename: tmdb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.themoviedb.org/api-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Movie Database\naid: tmdb\nurl: https://www.themoviedb.org/api-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the TMDB APIs or TMDB Content in connection with, including for training, a machine learning (ML) or\n    artificial intelligence (AI) based Application.\ntrain_genai:\n  stance: conditional\n  text: Training or validating a machine learning or artificial intelligence system (including large language models\n    and Chatbots) using TMDB content\nai_use:\n  stance: conditional\n  text: Using TMDB, the TMDB APIs, or TMDB Content on or in connection with a \"\
  destination\" website, search engine,\n    or interactive query-response system\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to cloak or conceal Your identity, or the identity of any website, program, service, application,\n    or other product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.themoviedb.org\n"
source_yaml_url: https://artifacts.apis.io/tmdb/ai-preferences/tmdb-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from The Movie Database's own page on 2026-11-10.
synthetic: false
tags:
- Catalog
- Discovery
- Entertainment
- Image
- Media
- Metadata
- Movies
- People
- Recommendations
- Reviews
- Search
- Streaming
- Trending
- TV
- Video
- Watch Providers
---
