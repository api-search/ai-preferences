---
api_specs:
- filename: agentline-cloud-agent-integration-api-openapi.yml
  format: yaml
  label: AgentLine Agent Integration API
  slug: agentline-cloud-agent-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-agent-integration-api-openapi.yml
- filename: agentline-cloud-agent-recharge-api-openapi.yml
  format: yaml
  label: AgentLine Agent Recharge API
  slug: agentline-cloud-agent-recharge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-agent-recharge-api-openapi.yml
- filename: agentline-cloud-agents-api-openapi.yml
  format: yaml
  label: AgentLine Agents API
  slug: agentline-cloud-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-agents-api-openapi.yml
- filename: agentline-cloud-auth-api-openapi.yml
  format: yaml
  label: AgentLine Auth API
  slug: agentline-cloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-auth-api-openapi.yml
- filename: agentline-cloud-billing-api-openapi.yml
  format: yaml
  label: AgentLine Billing API
  slug: agentline-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-billing-api-openapi.yml
- filename: agentline-cloud-calls-api-openapi.yml
  format: yaml
  label: AgentLine Calls API
  slug: agentline-cloud-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-calls-api-openapi.yml
- filename: agentline-cloud-contacts-api-openapi.yml
  format: yaml
  label: AgentLine Contacts API
  slug: agentline-cloud-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-contacts-api-openapi.yml
- filename: agentline-cloud-events-api-openapi.yml
  format: yaml
  label: AgentLine Events API
  slug: agentline-cloud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-events-api-openapi.yml
- filename: agentline-cloud-feedback-api-openapi.yml
  format: yaml
  label: AgentLine Feedback API
  slug: agentline-cloud-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-feedback-api-openapi.yml
- filename: agentline-cloud-health-api-openapi.yml
  format: yaml
  label: AgentLine Health API
  slug: agentline-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-health-api-openapi.yml
- filename: agentline-cloud-messages-api-openapi.yml
  format: yaml
  label: AgentLine Messages API
  slug: agentline-cloud-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-messages-api-openapi.yml
- filename: agentline-cloud-numbers-api-openapi.yml
  format: yaml
  label: AgentLine Numbers API
  slug: agentline-cloud-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-numbers-api-openapi.yml
- filename: agentline-cloud-usage-api-openapi.yml
  format: yaml
  label: AgentLine Usage API
  slug: agentline-cloud-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-usage-api-openapi.yml
- filename: agentline-cloud-voice-api-openapi.yml
  format: yaml
  label: AgentLine Voice API
  slug: agentline-cloud-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-voice-api-openapi.yml
- filename: agentline-cloud-webhooks-api-openapi.yml
  format: yaml
  label: AgentLine Webhooks API
  slug: agentline-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-webhooks-api-openapi.yml
- filename: agentline-cloud-x402-discovery-api-openapi.yml
  format: yaml
  label: AgentLine x402 Discovery API
  slug: agentline-cloud-x402-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-x402-discovery-api-openapi.yml
- filename: agentline-cloud-x402-keyless-api-openapi.yml
  format: yaml
  label: AgentLine x402 Keyless API
  slug: agentline-cloud-x402-keyless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-cloud/openapi/agentline-cloud-x402-keyless-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Paid, destructive, outbound or other consequential actions require approval each time for exact displayed details.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Paid, destructive, outbound or other consequential actions require approval each time for exact displayed details.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agentline.cloud/llms.txt
    x-probed: https://agentline.cloud
  train_ai:
    stance: prohibited
    text: Do not sell it, use it for unrelated advertising or profiling, infer sensitive characteristics for unrelated purposes, or use it for model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgentLine
provenance_date: '2026-11-09'
provider_name: AgentLine
provider_slug: agentline-cloud
slug: agentline-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: agentline-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentline.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentLine\naid: agentline-cloud\nurl: https://agentline.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Do not sell it, use it for unrelated advertising or profiling, infer sensitive characteristics for unrelated\n    purposes, or use it for model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Paid, destructive, outbound or other consequential actions require approval each time for exact displayed\n    details.\nagent_purchases:\n\
  \  stance: conditional\n  text: Paid, destructive, outbound or other consequential actions require approval each time for exact displayed\n    details.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agentline.cloud/llms.txt\n  x-probed: https://agentline.cloud\n"
source_yaml_url: https://artifacts.apis.io/agentline-cloud/ai-preferences/agentline-cloud-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from AgentLine's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Telephony
- Voice
- SMS
- Agents
---
