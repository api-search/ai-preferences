---
api_specs:
- filename: amazon-ec2-auto-scaling-auto-scaling-group-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Auto Scaling Group API
  slug: amazon-ec2-auto-scaling-auto-scaling-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-auto-scaling-group-api-openapi.yml
- filename: amazon-ec2-auto-scaling-launch-configuration-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Launch Configuration API
  slug: amazon-ec2-auto-scaling-launch-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-launch-configuration-api-openapi.yml
- filename: amazon-ec2-auto-scaling-lifecycle-hook-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Lifecycle Hook API
  slug: amazon-ec2-auto-scaling-lifecycle-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-lifecycle-hook-api-openapi.yml
- filename: amazon-ec2-auto-scaling-load-balancer-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Load Balancer API
  slug: amazon-ec2-auto-scaling-load-balancer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-load-balancer-api-openapi.yml
- filename: amazon-ec2-auto-scaling-load-balancer-target-group-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Load Balancer Target Group API
  slug: amazon-ec2-auto-scaling-load-balancer-target-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-load-balancer-target-group-api-openapi.yml
- filename: amazon-ec2-auto-scaling-notification-configuration-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Notification Configuration API
  slug: amazon-ec2-auto-scaling-notification-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-notification-configuration-api-openapi.yml
- filename: amazon-ec2-auto-scaling-operations-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Operations API
  slug: amazon-ec2-auto-scaling-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-operations-api-openapi.yml
- filename: amazon-ec2-auto-scaling-policy-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Policy API
  slug: amazon-ec2-auto-scaling-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-policy-api-openapi.yml
- filename: amazon-ec2-auto-scaling-scaling-plan-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Scaling Plan API
  slug: amazon-ec2-auto-scaling-scaling-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-scaling-plan-api-openapi.yml
- filename: amazon-ec2-auto-scaling-scheduled-action-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Scheduled Action API
  slug: amazon-ec2-auto-scaling-scheduled-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-scheduled-action-api-openapi.yml
- filename: amazon-ec2-auto-scaling-traffic-source-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Traffic Source API
  slug: amazon-ec2-auto-scaling-traffic-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-traffic-source-api-openapi.yml
- filename: amazon-ec2-auto-scaling-warm-pool-api-openapi.yml
  format: yaml
  label: Amazon EC2 Auto Scaling Ec2 Auto Scaling Warm Pool API
  slug: amazon-ec2-auto-scaling-warm-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ec2-auto-scaling/openapi/amazon-ec2-auto-scaling-warm-pool-api-openapi.yml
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
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon EC2 Auto Scaling
provenance_date: '2026-11-09'
provider_name: Amazon EC2 Auto Scaling
provider_slug: amazon-ec2-auto-scaling
slug: amazon-ec2-auto-scaling-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-ec2-auto-scaling-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon EC2 Auto Scaling\naid: amazon-ec2-auto-scaling\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-ec2-auto-scaling/ai-preferences/amazon-ec2-auto-scaling-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon EC2 Auto Scaling's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Auto-Scaling
- Compute
- EC2
- High Availability
- Scaling
---
