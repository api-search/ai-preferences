---
api_specs:
- filename: franklin-whole-home-authentication-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Authentication API
  slug: franklin-whole-home-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-authentication-api-openapi.yml
- filename: franklin-whole-home-device-data-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Device Data API
  slug: franklin-whole-home-device-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-device-data-api-openapi.yml
- filename: franklin-whole-home-devices-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Devices API
  slug: franklin-whole-home-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-devices-api-openapi.yml
- filename: franklin-whole-home-grid-events-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Grid Events API
  slug: franklin-whole-home-grid-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-grid-events-api-openapi.yml
- filename: franklin-whole-home-groups-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Groups API
  slug: franklin-whole-home-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-groups-api-openapi.yml
- filename: franklin-whole-home-modification-records-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Modification Records API
  slug: franklin-whole-home-modification-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-modification-records-api-openapi.yml
- filename: franklin-whole-home-sites-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Sites API
  slug: franklin-whole-home-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-sites-api-openapi.yml
- filename: franklin-whole-home-sunrun-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Sunrun API
  slug: franklin-whole-home-sunrun-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-sunrun-api-openapi.yml
- filename: franklin-whole-home-sunrun-sites-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Sunrun Sites API
  slug: franklin-whole-home-sunrun-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-sunrun-sites-api-openapi.yml
- filename: franklin-whole-home-sunrun-system-setup-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Sunrun System Setup API
  slug: franklin-whole-home-sunrun-system-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-sunrun-system-setup-api-openapi.yml
- filename: franklin-whole-home-system-settings-api-openapi.yml
  format: yaml
  label: Franklin Whole Home System Settings API
  slug: franklin-whole-home-system-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-system-settings-api-openapi.yml
- filename: franklin-whole-home-warnings-and-events-api-openapi.yml
  format: yaml
  label: Franklin Whole Home Warnings and Events API
  slug: franklin-whole-home-warnings-and-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/franklin-whole-home/openapi/franklin-whole-home-warnings-and-events-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by FranklinWH;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including without limitation by submitting portions of the service (e.g., screenshots) to generative artificial intelligence offerings
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.franklinwh.com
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
name: Franklin Whole Home
provenance_date: '2026-11-09'
provider_name: Franklin Whole Home
provider_slug: franklin-whole-home
slug: franklin-whole-home-ai-preferences
source_date: '2026-11-09'
source_filename: franklin-whole-home-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.franklinwh.com/cybersecurity/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Franklin Whole Home\naid: franklin-whole-home\nurl: https://www.franklinwh.com/cybersecurity/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: including without limitation by submitting portions of the service (e.g., screenshots) to generative artificial\n    intelligence offerings\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n\
  \    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by FranklinWH;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.franklinwh.com\n"
source_yaml_url: https://artifacts.apis.io/franklin-whole-home/ai-preferences/franklin-whole-home-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Franklin Whole Home's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Energy Storage
- Home Energy Management
- Solar
- Batteries
- IoT
- Smart Home
- Electric Vehicles
- Cleantech
- Device Telemetry
---
