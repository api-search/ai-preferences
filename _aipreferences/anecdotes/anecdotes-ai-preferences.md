---
api_specs:
- filename: anecdotes-analysis-rules-api-openapi.yml
  format: yaml
  label: anecdotes Analysis Rules API
  slug: anecdotes-analysis-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-analysis-rules-api-openapi.yml
- filename: anecdotes-authorization-api-openapi.yml
  format: yaml
  label: anecdotes Authorization API
  slug: anecdotes-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-authorization-api-openapi.yml
- filename: anecdotes-create-controls-api-openapi.yml
  format: yaml
  label: anecdotes Create Controls API
  slug: anecdotes-create-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-create-controls-api-openapi.yml
- filename: anecdotes-create-evidence-api-openapi.yml
  format: yaml
  label: anecdotes Create Evidence API
  slug: anecdotes-create-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-create-evidence-api-openapi.yml
- filename: anecdotes-custom-fields-api-openapi.yml
  format: yaml
  label: anecdotes Custom Fields API
  slug: anecdotes-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-custom-fields-api-openapi.yml
- filename: anecdotes-download-evidence-api-openapi.yml
  format: yaml
  label: anecdotes Download Evidence API
  slug: anecdotes-download-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-download-evidence-api-openapi.yml
- filename: anecdotes-findings-api-openapi.yml
  format: yaml
  label: anecdotes Findings API
  slug: anecdotes-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-findings-api-openapi.yml
- filename: anecdotes-framework-api-openapi.yml
  format: yaml
  label: anecdotes Framework API
  slug: anecdotes-framework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-framework-api-openapi.yml
- filename: anecdotes-gated-api-openapi.yml
  format: yaml
  label: anecdotes Gated API
  slug: anecdotes-gated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-gated-api-openapi.yml
- filename: anecdotes-policy-manager-api-openapi.yml
  format: yaml
  label: anecdotes Policy Manager API
  slug: anecdotes-policy-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-policy-manager-api-openapi.yml
- filename: anecdotes-public-api-openapi.yml
  format: yaml
  label: anecdotes Public API
  slug: anecdotes-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-public-api-openapi.yml
- filename: anecdotes-read-controls-api-openapi.yml
  format: yaml
  label: anecdotes Read Controls API
  slug: anecdotes-read-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-read-controls-api-openapi.yml
- filename: anecdotes-read-evidence-metadata-api-openapi.yml
  format: yaml
  label: anecdotes Read Evidence Metadata API
  slug: anecdotes-read-evidence-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-read-evidence-metadata-api-openapi.yml
- filename: anecdotes-requirements-api-openapi.yml
  format: yaml
  label: anecdotes Requirements API
  slug: anecdotes-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-requirements-api-openapi.yml
- filename: anecdotes-risk-api-openapi.yml
  format: yaml
  label: anecdotes Risk API
  slug: anecdotes-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-risk-api-openapi.yml
- filename: anecdotes-token-api-openapi.yml
  format: yaml
  label: anecdotes Token API
  slug: anecdotes-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-token-api-openapi.yml
- filename: anecdotes-update-control-metadata-api-openapi.yml
  format: yaml
  label: anecdotes Update Control Metadata API
  slug: anecdotes-update-control-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anecdotes/openapi/anecdotes-update-control-metadata-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: does not include the right to use any data mining, robots or similar data gathering or extraction methods.
  agent_onboarding:
    stance: prohibited
    text: By creating an account, you represent and warrant to us that you are not a bot or other automated methods.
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
    llms_txt_url: https://www.anecdotes.ai/llms.txt
    x-probed: https://www.anecdotes.ai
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
name: anecdotes
provenance_date: '2026-11-09'
provider_name: anecdotes
provider_slug: anecdotes
slug: anecdotes-ai-preferences
source_date: '2026-11-09'
source_filename: anecdotes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anecdotes.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: anecdotes\naid: anecdotes\nurl: https://www.anecdotes.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: By creating an account, you represent and warrant to us that you are not a bot or other automated methods.\nagent_actions:\n  stance: prohibited\n  text: does not include the right to use any data mining, robots or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.anecdotes.ai/llms.txt\n  x-probed: https://www.anecdotes.ai\n"
source_yaml_url: https://artifacts.apis.io/anecdotes/ai-preferences/anecdotes-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from anecdotes's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Compliance
- Governance
- Risk Management
- Security
- GRC
- Audit
- Evidence
- Continuous Compliance
- FedRAMP
- Artificial Intelligence
- Agents
---
