---
api_specs:
- filename: virtru-authorization-authorizationservice-api-openapi.yml
  format: yaml
  label: Virtru authorization.AuthorizationService API
  slug: virtru-authorization-authorizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-authorization-authorizationservice-api-openapi.yml
- filename: virtru-authorization-v2-authorizationservice-api-openapi.yml
  format: yaml
  label: Virtru authorization.v2.AuthorizationService API
  slug: virtru-authorization-v2-authorizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-authorization-v2-authorizationservice-api-openapi.yml
- filename: virtru-entityresolution-v2-entityresolutionservice-api-openapi.yml
  format: yaml
  label: Virtru Entityresolution.v2.Entity Resolution Service API
  slug: virtru-entityresolution-v2-entityresolutionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-entityresolution-v2-entityresolutionservice-api-openapi.yml
- filename: virtru-kas-accessservice-api-openapi.yml
  format: yaml
  label: Virtru Kas.Access Service API
  slug: virtru-kas-accessservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-kas-accessservice-api-openapi.yml
- filename: virtru-policy-actions-actionservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.actions.Action Service API
  slug: virtru-policy-actions-actionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-actions-actionservice-api-openapi.yml
- filename: virtru-policy-attributes-attributesservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.attributes.Attributes Service API
  slug: virtru-policy-attributes-attributesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-attributes-attributesservice-api-openapi.yml
- filename: virtru-policy-kasregistry-keyaccessserverregistryservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.kasregistry.Key Access Server Registry Service API
  slug: virtru-policy-kasregistry-keyaccessserverregistryservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-kasregistry-keyaccessserverregistryservice-api-openapi.yml
- filename: virtru-policy-keymanagement-keymanagementservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.keymanagement.Key Management Service API
  slug: virtru-policy-keymanagement-keymanagementservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-keymanagement-keymanagementservice-api-openapi.yml
- filename: virtru-policy-namespaces-namespaceservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.namespaces.Namespace Service API
  slug: virtru-policy-namespaces-namespaceservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-namespaces-namespaceservice-api-openapi.yml
- filename: virtru-policy-obligations-service-api-openapi.yml
  format: yaml
  label: Virtru Policy.obligations.Service API
  slug: virtru-policy-obligations-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-obligations-service-api-openapi.yml
- filename: virtru-policy-registeredresources-registeredresourcesservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.registeredresources.Registered Resources Service API
  slug: virtru-policy-registeredresources-registeredresourcesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-registeredresources-registeredresourcesservice-api-openapi.yml
- filename: virtru-policy-resourcemapping-resourcemappingservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.resourcemapping.Resource Mapping Service API
  slug: virtru-policy-resourcemapping-resourcemappingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-resourcemapping-resourcemappingservice-api-openapi.yml
- filename: virtru-policy-subjectmapping-subjectmappingservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.subjectmapping.Subject Mapping Service API
  slug: virtru-policy-subjectmapping-subjectmappingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-subjectmapping-subjectmappingservice-api-openapi.yml
- filename: virtru-wellknownconfiguration-wellknownservice-api-openapi.yml
  format: yaml
  label: Virtru Wellknownconfiguration.Well Known Service API
  slug: virtru-wellknownconfiguration-wellknownservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-wellknownconfiguration-wellknownservice-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: decompile, disassemble, scrape, or reverse engineer the Materials or Virtru Services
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
    x-probed: https://www.virtru.com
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
name: Virtru
provenance_date: '2026-11-10'
provider_name: Virtru
provider_slug: virtru
slug: virtru-ai-preferences
source_date: '2026-11-10'
source_filename: virtru-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.virtru.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Virtru\naid: virtru\nurl: https://www.virtru.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: decompile, disassemble, scrape, or reverse engineer the Materials or Virtru Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.virtru.com\n"
source_yaml_url: https://artifacts.apis.io/virtru/ai-preferences/virtru-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Virtru's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cybersecurity
- Data Security
- Encryption
- Access Control
- Zero Trust
- Privacy
- OpenTDF
- Key Management
---
