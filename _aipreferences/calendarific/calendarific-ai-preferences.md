---
api_specs:
- filename: calendarific-countries-api-openapi.yml
  format: yaml
  label: Calendarific Countries API
  slug: calendarific-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-countries-api-openapi.yml
- filename: calendarific-holidays-api-openapi.yml
  format: yaml
  label: Calendarific Holidays API
  slug: calendarific-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-holidays-api-openapi.yml
- filename: calendarific-languages-api-openapi.yml
  format: yaml
  label: Calendarific Languages API
  slug: calendarific-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-languages-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematically download, scrape, crawl, or extract Data beyond normal API usage, including any attempt to reconstruct or replicate the Data or any substantial portion thereof;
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
    x-probed: https://calendarific.com
  train_ai:
    stance: prohibited
    text: Use the Data (wholly or in part) to train, fine-tune, or otherwise develop any machine learning model, artificial intelligence system, or automated dataset;
  train_genai:
    stance: prohibited
    text: Use the Data (wholly or in part) to train, fine-tune, or otherwise develop any machine learning model, artificial intelligence system, or automated dataset;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Calendarific
provenance_date: '2026-11-09'
provider_name: Calendarific
provider_slug: calendarific
slug: calendarific-ai-preferences
source_date: '2026-11-09'
source_filename: calendarific-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calendarific.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calendarific\naid: calendarific\nurl: https://calendarific.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Data (wholly or in part) to train, fine-tune, or otherwise develop any machine learning model, artificial\n    intelligence system, or automated dataset;\ntrain_genai:\n  stance: prohibited\n  text: Use the Data (wholly or in part) to train, fine-tune, or otherwise develop any machine learning model, artificial\n    intelligence system, or automated dataset;\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Systematically download, scrape, crawl, or extract Data beyond normal API usage, including any attempt to\n    reconstruct or replicate the Data or any substantial portion thereof;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://calendarific.com\n"
source_yaml_url: https://artifacts.apis.io/calendarific/ai-preferences/calendarific-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Calendarific's own page on 2026-11-09.
synthetic: false
tags:
- Calendar
- Public APIs
- Holidays
- Worldwide
- Localization
---
