---
api_specs:
- filename: decide-fyi-action-execution-api-openapi.yml
  format: yaml
  label: decide-fyi Action Execution API
  slug: decide-fyi-action-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-action-execution-api-openapi.yml
- filename: decide-fyi-anomalies-api-openapi.yml
  format: yaml
  label: decide-fyi Anomalies API
  slug: decide-fyi-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-anomalies-api-openapi.yml
- filename: decide-fyi-audit-chain-api-openapi.yml
  format: yaml
  label: decide-fyi Audit Chain API
  slug: decide-fyi-audit-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-audit-chain-api-openapi.yml
- filename: decide-fyi-benchmarks-api-openapi.yml
  format: yaml
  label: decide-fyi Benchmarks API
  slug: decide-fyi-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-benchmarks-api-openapi.yml
- filename: decide-fyi-confidence-api-openapi.yml
  format: yaml
  label: decide-fyi Confidence API
  slug: decide-fyi-confidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-confidence-api-openapi.yml
- filename: decide-fyi-counterfactuals-api-openapi.yml
  format: yaml
  label: decide-fyi Counterfactuals API
  slug: decide-fyi-counterfactuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-counterfactuals-api-openapi.yml
- filename: decide-fyi-crm-sync-api-openapi.yml
  format: yaml
  label: decide-fyi CRM Sync API
  slug: decide-fyi-crm-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-crm-sync-api-openapi.yml
- filename: decide-fyi-decision-packets-api-openapi.yml
  format: yaml
  label: decide-fyi Decision Packets API
  slug: decide-fyi-decision-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-decision-packets-api-openapi.yml
- filename: decide-fyi-decision-protocol-api-openapi.yml
  format: yaml
  label: decide-fyi Decision Protocol API
  slug: decide-fyi-decision-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-decision-protocol-api-openapi.yml
- filename: decide-fyi-effectiveness-api-openapi.yml
  format: yaml
  label: decide-fyi Effectiveness API
  slug: decide-fyi-effectiveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-effectiveness-api-openapi.yml
- filename: decide-fyi-outcome-tracking-api-openapi.yml
  format: yaml
  label: decide-fyi Outcome Tracking API
  slug: decide-fyi-outcome-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-outcome-tracking-api-openapi.yml
- filename: decide-fyi-policy-patterns-api-openapi.yml
  format: yaml
  label: decide-fyi Policy Patterns API
  slug: decide-fyi-policy-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-policy-patterns-api-openapi.yml
- filename: decide-fyi-registries-api-openapi.yml
  format: yaml
  label: decide-fyi Registries API
  slug: decide-fyi-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-registries-api-openapi.yml
- filename: decide-fyi-verification-api-openapi.yml
  format: yaml
  label: decide-fyi Verification API
  slug: decide-fyi-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decide-fyi/openapi/decide-fyi-verification-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: 'Purchasing credit does not grant an agent a budget: approve the account spending limit and each bounded client grant separately.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.decide.fyi/llms.txt
    x-probed: https://decide.fyi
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
name: decide-fyi
provenance_date: '2026-11-09'
provider_name: decide-fyi
provider_slug: decide-fyi
slug: decide-fyi-ai-preferences
source_date: '2026-11-09'
source_filename: decide-fyi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.decide.fyi/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: decide-fyi\naid: decide-fyi\nurl: https://www.decide.fyi/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: 'Purchasing credit does not grant an agent a budget: approve the account spending limit and each bounded\n    client grant separately.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.decide.fyi/llms.txt\n\
  \  x-probed: https://decide.fyi\n"
source_yaml_url: https://artifacts.apis.io/decide-fyi/ai-preferences/decide-fyi-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from decide-fyi's own page on 2026-11-09.
synthetic: false
tags:
- Decision API
- Rule Engine
- Software-as-a-Service
- Automation
- Runtime
---
