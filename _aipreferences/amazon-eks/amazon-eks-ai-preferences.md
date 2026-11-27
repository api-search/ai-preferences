---
api_specs:
- filename: amazon-eks-clusters-api-openapi.yml
  format: yaml
  label: Amazon EKS Clusters API
  slug: amazon-eks-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-clusters-api-openapi.yml
- filename: amazon-eks-fargate-profiles-api-openapi.yml
  format: yaml
  label: Amazon EKS Fargate Profiles API
  slug: amazon-eks-fargate-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-fargate-profiles-api-openapi.yml
- filename: amazon-eks-node-groups-api-openapi.yml
  format: yaml
  label: Amazon EKS Node Groups API
  slug: amazon-eks-node-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-node-groups-api-openapi.yml
- filename: amazon-eks-add-ons-api-openapi.yml
  format: yaml
  label: Amazon EKS Add Ons API
  slug: amazon-eks-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-add-ons-api-openapi.yml
- filename: amazon-eks-access-entries-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Access Entries API
  slug: amazon-eks-access-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-access-entries-api-openapi.yml
- filename: amazon-eks-access-policies-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Access Policies API
  slug: amazon-eks-access-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-access-policies-api-openapi.yml
- filename: amazon-eks-capabilities-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Capabilities API
  slug: amazon-eks-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-capabilities-api-openapi.yml
- filename: amazon-eks-certificate-authorities-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Certificate Authorities API
  slug: amazon-eks-certificate-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-certificate-authorities-api-openapi.yml
- filename: amazon-eks-eks-anywhere-subscriptions-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Eks Anywhere Subscriptions API
  slug: amazon-eks-eks-anywhere-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-eks-anywhere-subscriptions-api-openapi.yml
- filename: amazon-eks-identity-provider-configs-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Identity Provider Configs API
  slug: amazon-eks-identity-provider-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-identity-provider-configs-api-openapi.yml
- filename: amazon-eks-operations-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Operations API
  slug: amazon-eks-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-operations-api-openapi.yml
- filename: amazon-eks-pod-identity-associations-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Pod Identity Associations API
  slug: amazon-eks-pod-identity-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-pod-identity-associations-api-openapi.yml
- filename: amazon-eks-tags-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Tags API
  slug: amazon-eks-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-tags-api-openapi.yml
- filename: amazon-eks-updates-api-openapi.yml
  format: yaml
  label: Amazon EKS Eks Updates API
  slug: amazon-eks-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-eks/openapi/amazon-eks-updates-api-openapi.yml
claim_count: 2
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
    text: If you use any artificial intelligence and machine learning Services, features, and functionality (including third-party models) that we provide, it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations, and the AWS Responsible AI Policy .
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence by configuring an AI services opt-out policy using AWS Organizations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon EKS
provenance_date: '2026-11-09'
provider_name: Amazon EKS
provider_slug: amazon-eks
slug: amazon-eks-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-eks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon EKS\naid: amazon-eks\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you use any artificial intelligence and machine learning Services, features, and functionality (including\n    third-party models) that we provide, it’s your responsibility to\
  \ ensure that your use complies with all applicable\n    laws, rules, and regulations, and the AWS Responsible AI Policy .\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-eks/ai-preferences/amazon-eks-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon EKS's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Container Orchestration
- Containers
- EKS
- Kubernetes
---
