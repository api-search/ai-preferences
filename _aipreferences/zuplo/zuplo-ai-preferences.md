---
api_specs:
- filename: zuplo-api-keys-buckets-api-openapi.yml
  format: yaml
  label: Zuplo API Keys - Buckets API
  slug: zuplo-api-keys-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-api-keys-buckets-api-openapi.yml
- filename: zuplo-api-keys-consumers-api-openapi.yml
  format: yaml
  label: Zuplo API Keys - Consumers API
  slug: zuplo-api-keys-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-api-keys-consumers-api-openapi.yml
- filename: zuplo-api-keys-keys-api-openapi.yml
  format: yaml
  label: Zuplo API Keys - Keys API
  slug: zuplo-api-keys-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-api-keys-keys-api-openapi.yml
- filename: zuplo-api-keys-managers-api-openapi.yml
  format: yaml
  label: Zuplo API Keys - Managers API
  slug: zuplo-api-keys-managers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-api-keys-managers-api-openapi.yml
- filename: zuplo-audit-logs-api-openapi.yml
  format: yaml
  label: Zuplo Audit Logs API
  slug: zuplo-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-audit-logs-api-openapi.yml
- filename: zuplo-custom-domains-api-openapi.yml
  format: yaml
  label: Zuplo Custom Domains API
  slug: zuplo-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-custom-domains-api-openapi.yml
- filename: zuplo-deployments-api-openapi.yml
  format: yaml
  label: Zuplo Deployments API
  slug: zuplo-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-deployments-api-openapi.yml
- filename: zuplo-mcp-servers-api-openapi.yml
  format: yaml
  label: Zuplo MCP Servers API
  slug: zuplo-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-mcp-servers-api-openapi.yml
- filename: zuplo-tunnel-services-api-openapi.yml
  format: yaml
  label: Zuplo Tunnel Services API
  slug: zuplo-tunnel-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-tunnel-services-api-openapi.yml
- filename: zuplo-tunnels-api-openapi.yml
  format: yaml
  label: Zuplo Tunnels API
  slug: zuplo-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-tunnels-api-openapi.yml
- filename: zuplo-variables-api-openapi.yml
  format: yaml
  label: Zuplo Variables API
  slug: zuplo-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-variables-api-openapi.yml
- filename: zuplo-open-api-api-openapi.yml
  format: yaml
  label: Zuplo Open API
  slug: zuplo-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-open-api-api-openapi.yml
- filename: zuplo-whoami-api-openapi.yml
  format: yaml
  label: Zuplo Whoami API
  slug: zuplo-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuplo/openapi/zuplo-whoami-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer Content submitted to that feature may be processed by such models solely to provide the AI Feature to Customer.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://zuplo.com/llms.txt
    x-probed: https://www.zuplo.com
  train_ai:
    stance: prohibited
    text: Provider will not use Customer Content to develop, train, fine-tune, or otherwise improve any artificial intelligence or machine learning model, whether owned by Provider or a third party.
  train_genai:
    stance: prohibited
    text: Provider will not use Customer Content to develop, train, fine-tune, or otherwise improve any artificial intelligence or machine learning model, whether owned by Provider or a third party.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zuplo
provenance_date: '2026-11-10'
provider_name: Zuplo
provider_slug: zuplo
slug: zuplo-ai-preferences
source_date: '2026-11-10'
source_filename: zuplo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zuplo.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zuplo\naid: zuplo\nurl: https://zuplo.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Provider will not use Customer Content to develop, train, fine-tune, or otherwise improve any artificial\n    intelligence or machine learning model, whether owned by Provider or a third party.\ntrain_genai:\n  stance: prohibited\n  text: Provider will not use Customer Content to develop, train, fine-tune, or otherwise improve any artificial\n    intelligence or machine learning model, whether owned by Provider or a third party.\nai_use:\n  stance: conditional\n  text: Customer Content\
  \ submitted to that feature may be processed by such models solely to provide the AI Feature\n    to Customer.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://zuplo.com/llms.txt\n  x-probed: https://www.zuplo.com\n"
source_yaml_url: https://artifacts.apis.io/zuplo/ai-preferences/zuplo-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Zuplo's own page on 2026-11-10.
synthetic: false
tags:
- AI Gateway
- API Management
- Gateways
- Platform
- API Gateway
- MCP Gateway
- Authentication
- Rate Limiting
- Spend Management
- Developer Tools
---
