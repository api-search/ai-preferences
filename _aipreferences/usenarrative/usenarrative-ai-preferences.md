---
api_specs:
- filename: usenarrative-health-api-openapi.yml
  format: yaml
  label: Narrative Sports Health API
  slug: usenarrative-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-health-api-openapi.yml
- filename: usenarrative-highlight-packages-api-openapi.yml
  format: yaml
  label: Narrative Sports Highlight Packages API
  slug: usenarrative-highlight-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-highlight-packages-api-openapi.yml
- filename: usenarrative-highlights-api-openapi.yml
  format: yaml
  label: Narrative Sports Highlights API
  slug: usenarrative-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-highlights-api-openapi.yml
- filename: usenarrative-projects-api-openapi.yml
  format: yaml
  label: Narrative Sports Projects API
  slug: usenarrative-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-projects-api-openapi.yml
- filename: usenarrative-recaps-api-openapi.yml
  format: yaml
  label: Narrative Sports Recaps API
  slug: usenarrative-recaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-recaps-api-openapi.yml
- filename: usenarrative-tasks-api-openapi.yml
  format: yaml
  label: Narrative Sports Tasks API
  slug: usenarrative-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usenarrative/openapi/usenarrative-tasks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, or use automated means to access the Service beyond any published API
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
    x-probed: https://www.narrative-sports.com
  train_ai:
    stance: conditional
    text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.
  train_genai:
    stance: conditional
    text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Narrative Sports
provenance_date: '2026-11-10'
provider_name: Narrative Sports
provider_slug: usenarrative
slug: usenarrative-ai-preferences
source_date: '2026-11-10'
source_filename: usenarrative-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usenarrative.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Narrative Sports\naid: usenarrative\nurl: https://usenarrative.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.\ntrain_genai:\n  stance: conditional\n  text: We do not use Your Content to train generative AI models except with your explicit, separate opt-in.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, or use automated means to access the Service beyond any published\
  \ API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.narrative-sports.com\n"
source_yaml_url: https://artifacts.apis.io/usenarrative/ai-preferences/usenarrative-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Narrative Sports's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Video
- Artificial Intelligence
- Highlights
- Broadcasting
- Media
- Sports Technology
---
