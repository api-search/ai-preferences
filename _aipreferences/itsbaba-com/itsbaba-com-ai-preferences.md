---
api_specs:
- filename: itsbaba-com-account-terms-api-openapi.yml
  format: yaml
  label: itsbaba-com Account Terms API
  slug: itsbaba-com-account-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-account-terms-api-openapi.yml
- filename: itsbaba-com-blindspots-api-openapi.yml
  format: yaml
  label: itsbaba-com Blindspots API
  slug: itsbaba-com-blindspots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-blindspots-api-openapi.yml
- filename: itsbaba-com-brief-api-openapi.yml
  format: yaml
  label: itsbaba-com Brief API
  slug: itsbaba-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-brief-api-openapi.yml
- filename: itsbaba-com-changes-api-openapi.yml
  format: yaml
  label: itsbaba-com Changes API
  slug: itsbaba-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-changes-api-openapi.yml
- filename: itsbaba-com-directionality-api-openapi.yml
  format: yaml
  label: itsbaba-com Directionality API
  slug: itsbaba-com-directionality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-directionality-api-openapi.yml
- filename: itsbaba-com-export-api-openapi.yml
  format: yaml
  label: itsbaba-com Export API
  slug: itsbaba-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-export-api-openapi.yml
- filename: itsbaba-com-hebrew-api-openapi.yml
  format: yaml
  label: itsbaba-com Hebrew API
  slug: itsbaba-com-hebrew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-hebrew-api-openapi.yml
- filename: itsbaba-com-medical-api-openapi.yml
  format: yaml
  label: itsbaba-com Medical API
  slug: itsbaba-com-medical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-medical-api-openapi.yml
- filename: itsbaba-com-people-api-openapi.yml
  format: yaml
  label: itsbaba-com People API
  slug: itsbaba-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-people-api-openapi.yml
- filename: itsbaba-com-reference-api-openapi.yml
  format: yaml
  label: itsbaba-com Reference API
  slug: itsbaba-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-reference-api-openapi.yml
- filename: itsbaba-com-search-api-openapi.yml
  format: yaml
  label: itsbaba-com Search API
  slug: itsbaba-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-search-api-openapi.yml
- filename: itsbaba-com-sources-api-openapi.yml
  format: yaml
  label: itsbaba-com Sources API
  slug: itsbaba-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-sources-api-openapi.yml
- filename: itsbaba-com-stories-api-openapi.yml
  format: yaml
  label: itsbaba-com Stories API
  slug: itsbaba-com-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-stories-api-openapi.yml
- filename: itsbaba-com-threads-api-openapi.yml
  format: yaml
  label: itsbaba-com Threads API
  slug: itsbaba-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-threads-api-openapi.yml
- filename: itsbaba-com-topics-api-openapi.yml
  format: yaml
  label: itsbaba-com Topics API
  slug: itsbaba-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-topics-api-openapi.yml
- filename: itsbaba-com-translation-api-openapi.yml
  format: yaml
  label: itsbaba-com Translation API
  slug: itsbaba-com-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-translation-api-openapi.yml
- filename: itsbaba-com-trending-api-openapi.yml
  format: yaml
  label: itsbaba-com Trending API
  slug: itsbaba-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsbaba-com/openapi/itsbaba-com-trending-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, or other automated means to access the Services, except through the documented HebrewCore API within your plan's usage limits
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The baba App, Web App, and Chrome Extension use third-party artificial intelligence to generate translations.
  signals:
    ai_txt_url: https://itsbaba.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://itsbaba.com/llms.txt
    x-probed: https://itsbaba.com
  train_ai:
    stance: prohibited
    text: We do not use your translations, images, or learning answers to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your translations, images, or learning answers to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: itsbaba-com
provenance_date: '2026-11-09'
provider_name: itsbaba-com
provider_slug: itsbaba-com
slug: itsbaba-com-ai-preferences
source_date: '2026-11-09'
source_filename: itsbaba-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.itsbaba.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: itsbaba-com\naid: itsbaba-com\nurl: https://www.itsbaba.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your translations, images, or learning answers to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your translations, images, or learning answers to train AI models.\nai_use:\n  stance: allowed\n  text: The baba App, Web App, and Chrome Extension use third-party artificial intelligence to generate translations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper,\
  \ or other automated means to access the Services, except through the documented\n    HebrewCore API within your plan's usage limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://itsbaba.com/ai.txt\n  llms_txt_url: https://itsbaba.com/llms.txt\n  x-probed: https://itsbaba.com\n"
source_yaml_url: https://artifacts.apis.io/itsbaba-com/ai-preferences/itsbaba-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from itsbaba-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Translation
- Hebrew
- Language
---
