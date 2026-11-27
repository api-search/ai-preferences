---
api_specs:
- filename: aitwire-com-api-keys-api-openapi.yml
  format: yaml
  label: aitwire-com API Keys API
  slug: aitwire-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-api-keys-api-openapi.yml
- filename: aitwire-com-attribution-api-openapi.yml
  format: yaml
  label: aitwire-com Attribution API
  slug: aitwire-com-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-attribution-api-openapi.yml
- filename: aitwire-com-authority-api-openapi.yml
  format: yaml
  label: aitwire-com Authority API
  slug: aitwire-com-authority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-authority-api-openapi.yml
- filename: aitwire-com-billing-api-openapi.yml
  format: yaml
  label: aitwire-com Billing API
  slug: aitwire-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-billing-api-openapi.yml
- filename: aitwire-com-drift-api-openapi.yml
  format: yaml
  label: aitwire-com Drift API
  slug: aitwire-com-drift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-drift-api-openapi.yml
- filename: aitwire-com-entities-api-openapi.yml
  format: yaml
  label: aitwire-com Entities API
  slug: aitwire-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-entities-api-openapi.yml
- filename: aitwire-com-scans-api-openapi.yml
  format: yaml
  label: aitwire-com Scans API
  slug: aitwire-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-scans-api-openapi.yml
- filename: aitwire-com-webhooks-api-openapi.yml
  format: yaml
  label: aitwire-com Webhooks API
  slug: aitwire-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitwire-com/openapi/aitwire-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (k) use Monitoring Probes, probe results, or AI system interaction data to reverse-engineer, benchmark, or exploit the internals of third-party Automated Agents beyond what is necessary for the intended monitoring purpose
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
    ai_txt_url: https://aitwire.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aitwire.com/llms.txt
    x-probed: https://aitwire.com
  train_ai:
    stance: conditional
    text: AITWIRE may use anonymized and aggregated patterns, performance data, and structural insights derived from AI-Generated Content across all customers to improve the Service, train models, refine generation algorithms, and develop new features
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: aitwire-com
provenance_date: '2026-11-09'
provider_name: aitwire-com
provider_slug: aitwire-com
slug: aitwire-com-ai-preferences
source_date: '2026-11-09'
source_filename: aitwire-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aitwire.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aitwire-com\naid: aitwire-com\nurl: https://aitwire.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: AITWIRE may use anonymized and aggregated patterns, performance data, and structural insights derived from\n    AI-Generated Content across all customers to improve the Service, train models, refine generation algorithms,\n    and develop new features\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (k) use Monitoring\
  \ Probes, probe results, or AI system interaction data to reverse-engineer, benchmark,\n    or exploit the internals of third-party Automated Agents beyond what is necessary for the intended monitoring\n    purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://aitwire.com/ai.txt\n  llms_txt_url: https://aitwire.com/llms.txt\n  x-probed: https://aitwire.com\n"
source_yaml_url: https://artifacts.apis.io/aitwire-com/ai-preferences/aitwire-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from aitwire-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- IoT
- Connectivity
- Industrial
---
