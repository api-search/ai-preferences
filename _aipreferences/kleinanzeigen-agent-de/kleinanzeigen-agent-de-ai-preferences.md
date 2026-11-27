---
api_specs:
- filename: kleinanzeigen-agent-de-ads-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Ads API
  slug: kleinanzeigen-agent-de-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-ads-api-openapi.yml
- filename: kleinanzeigen-agent-de-categories-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Categories API
  slug: kleinanzeigen-agent-de-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-categories-api-openapi.yml
- filename: kleinanzeigen-agent-de-history-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de History API
  slug: kleinanzeigen-agent-de-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-history-api-openapi.yml
- filename: kleinanzeigen-agent-de-locations-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Locations API
  slug: kleinanzeigen-agent-de-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-locations-api-openapi.yml
- filename: kleinanzeigen-agent-de-search-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Search API
  slug: kleinanzeigen-agent-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-search-api-openapi.yml
- filename: kleinanzeigen-agent-de-sellers-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Sellers API
  slug: kleinanzeigen-agent-de-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-sellers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: das Scrapen, Spiegeln oder anderweitige systematische Auslesen unseres Dienstes selbst (anstelle der vorgesehenen API-Nutzung)
  agent_onboarding:
    stance: prohibited
    text: das Anlegen mehrerer Konten zur Umgehung von Limits oder Preisstrukturen sowie automatisierte Account-Erstellung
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
    llms_txt_url: https://kleinanzeigen-agent.de/llms.txt
    x-probed: https://kleinanzeigen-agent.de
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
name: kleinanzeigen-agent-de
provenance_date: '2026-11-09'
provider_name: kleinanzeigen-agent-de
provider_slug: kleinanzeigen-agent-de
slug: kleinanzeigen-agent-de-ai-preferences
source_date: '2026-11-09'
source_filename: kleinanzeigen-agent-de-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kleinanzeigen-agent.de/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: kleinanzeigen-agent-de\naid: kleinanzeigen-agent-de\nurl: https://kleinanzeigen-agent.de/agb\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: das Anlegen mehrerer Konten zur Umgehung von Limits oder Preisstrukturen sowie automatisierte Account-Erstellung\nagent_actions:\n  stance: prohibited\n  text: das Scrapen, Spiegeln oder anderweitige systematische Auslesen unseres Dienstes selbst (anstelle der vorgesehenen\n    API-Nutzung)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://kleinanzeigen-agent.de/llms.txt\n  x-probed: https://kleinanzeigen-agent.de\n"
source_yaml_url: https://artifacts.apis.io/kleinanzeigen-agent-de/ai-preferences/kleinanzeigen-agent-de-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from kleinanzeigen-agent-de's own page on 2026-11-09.
synthetic: false
tags:
- Search
- Monitoring
- Market Analysis
- Germany
- Kleinanzeigen
---
