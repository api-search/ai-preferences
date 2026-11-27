---
api_specs:
- filename: upsie-authorization-api-openapi.yml
  format: yaml
  label: Upsie Authorization API
  slug: upsie-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-authorization-api-openapi.yml
- filename: upsie-repair-assignments-repairassignments-api-openapi.yml
  format: yaml
  label: Upsie Repair Assignments (/repairassignments) API
  slug: upsie-repair-assignments-repairassignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-assignments-repairassignments-api-openapi.yml
- filename: upsie-repair-categories-api-openapi.yml
  format: yaml
  label: Upsie Repair Categories API
  slug: upsie-repair-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-categories-api-openapi.yml
- filename: upsie-repair-item-templates-api-openapi.yml
  format: yaml
  label: Upsie Repair Item Templates API
  slug: upsie-repair-item-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-item-templates-api-openapi.yml
- filename: upsie-repair-items-repairitems-api-openapi.yml
  format: yaml
  label: Upsie Repair Items (/repairitems) API
  slug: upsie-repair-items-repairitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-items-repairitems-api-openapi.yml
- filename: upsie-repair-notes-api-openapi.yml
  format: yaml
  label: Upsie Repair Notes API
  slug: upsie-repair-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repair-notes-api-openapi.yml
- filename: upsie-repairs-repairs-api-openapi.yml
  format: yaml
  label: Upsie Repairs (/repairs) API
  slug: upsie-repairs-repairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-repairs-repairs-api-openapi.yml
- filename: upsie-webhooks-api-openapi.yml
  format: yaml
  label: Upsie Webhooks API
  slug: upsie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsie/openapi/upsie-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise;
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://upsie.com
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
name: Upsie
provenance_date: '2026-11-10'
provider_name: Upsie
provider_slug: upsie
slug: upsie-ai-preferences
source_date: '2026-11-10'
source_filename: upsie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.termly.io/policy-viewer/policy.html?policyUUID=e4aa24cb-f6f6-4ebd-95bc-5e963adcacb1
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Upsie\naid: upsie\nurl: https://app.termly.io/policy-viewer/policy.html?policyUUID=e4aa24cb-f6f6-4ebd-95bc-5e963adcacb1\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise;\nagent_purchases:\n  stance: prohibited\n  text: Use a\
  \ buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://upsie.com\n"
source_yaml_url: https://artifacts.apis.io/upsie/ai-preferences/upsie-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Upsie's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Warranties
- Protection-Plans
- Consumer Electronics
- Repairs
- Insurance
---
