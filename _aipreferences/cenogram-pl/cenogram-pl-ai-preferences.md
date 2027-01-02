---
api_specs:
- filename: cenogram-pl-demographics-api-openapi.yml
  format: yaml
  label: Cenogram Demographics API
  slug: cenogram-pl-demographics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-demographics-api-openapi.yml
- filename: cenogram-pl-infrastructure-api-openapi.yml
  format: yaml
  label: Cenogram Infrastructure API
  slug: cenogram-pl-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-infrastructure-api-openapi.yml
- filename: cenogram-pl-locations-api-openapi.yml
  format: yaml
  label: Cenogram Locations API
  slug: cenogram-pl-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-locations-api-openapi.yml
- filename: cenogram-pl-parcels-api-openapi.yml
  format: yaml
  label: Cenogram Parcels API
  slug: cenogram-pl-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-parcels-api-openapi.yml
- filename: cenogram-pl-spatial-api-openapi.yml
  format: yaml
  label: Cenogram Spatial API
  slug: cenogram-pl-spatial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-spatial-api-openapi.yml
- filename: cenogram-pl-statistics-api-openapi.yml
  format: yaml
  label: Cenogram Statistics API
  slug: cenogram-pl-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-statistics-api-openapi.yml
- filename: cenogram-pl-transactions-api-openapi.yml
  format: yaml
  label: Cenogram Transactions API
  slug: cenogram-pl-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-transactions-api-openapi.yml
- filename: cenogram-pl-districts-api-openapi.yml
  format: yaml
  label: Cenogram Districts API
  slug: cenogram-pl-districts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-districts-api-openapi.yml
- filename: cenogram-pl-infrastructure-signals-api-openapi.yml
  format: yaml
  label: Cenogram Infrastructure Signals API
  slug: cenogram-pl-infrastructure-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-infrastructure-signals-api-openapi.yml
- filename: cenogram-pl-permits-api-openapi.yml
  format: yaml
  label: Cenogram Permits API
  slug: cenogram-pl-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-permits-api-openapi.yml
- filename: cenogram-pl-price-per-m2-api-openapi.yml
  format: yaml
  label: Cenogram Price Per M2 API
  slug: cenogram-pl-price-per-m2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-price-per-m2-api-openapi.yml
- filename: cenogram-pl-stats-api-openapi.yml
  format: yaml
  label: Cenogram Stats API
  slug: cenogram-pl-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-stats-api-openapi.yml
- filename: cenogram-pl-streets-api-openapi.yml
  format: yaml
  label: Cenogram Streets API
  slug: cenogram-pl-streets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-streets-api-openapi.yml
- filename: cenogram-pl-valuations-api-openapi.yml
  format: yaml
  label: Cenogram Valuations API
  slug: cenogram-pl-valuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cenogram-pl/openapi/cenogram-pl-valuations-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatycznego masowego pobierania danych za pomocą scraperów, botów lub podobnych narzędzi
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Dane pozyskane przez MCP Server Użytkownik zobowiązany jest wykorzystywać wyłącznie w ramach aktywnej sesji.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cenogram.pl/llms.txt
    x-probed: https://cenogram.pl
  train_ai:
    stance: prohibited
    text: Wykorzystywania Danych jako danych treningowych, walidacyjnych lub ewaluacyjnych do trenowania, dostrajania (fine-tuning) lub ulepszania modeli AI, modeli językowych (LLM) lub jakichkolwiek systemów uczenia maszynowego
  train_genai:
    stance: prohibited
    text: Wykorzystywania Danych jako danych treningowych, walidacyjnych lub ewaluacyjnych do trenowania, dostrajania (fine-tuning) lub ulepszania modeli AI, modeli językowych (LLM) lub jakichkolwiek systemów uczenia maszynowego
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cenogram
provenance_date: '2026-11-09'
provider_name: Cenogram
provider_slug: cenogram-pl
slug: cenogram-pl-ai-preferences
source_date: '2026-11-09'
source_filename: cenogram-pl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cenogram.pl/regulamin
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cenogram\naid: cenogram-pl\nurl: https://cenogram.pl/regulamin\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Wykorzystywania Danych jako danych treningowych, walidacyjnych lub ewaluacyjnych do trenowania, dostrajania\n    (fine-tuning) lub ulepszania modeli AI, modeli językowych (LLM) lub jakichkolwiek systemów uczenia maszynowego\ntrain_genai:\n  stance: prohibited\n  text: Wykorzystywania Danych jako danych treningowych, walidacyjnych lub ewaluacyjnych do trenowania, dostrajania\n    (fine-tuning) lub ulepszania modeli AI, modeli językowych (LLM) lub jakichkolwiek systemów uczenia\
  \ maszynowego\nai_use:\n  stance: conditional\n  text: Dane pozyskane przez MCP Server Użytkownik zobowiązany jest wykorzystywać wyłącznie w ramach aktywnej sesji.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatycznego masowego pobierania danych za pomocą scraperów, botów lub podobnych narzędzi\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cenogram.pl/llms.txt\n  x-probed: https://cenogram.pl\n"
source_yaml_url: https://artifacts.apis.io/cenogram-pl/ai-preferences/cenogram-pl-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Cenogram's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- Data
- Analytics
- Poland
---
