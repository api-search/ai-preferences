---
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
    stance: allowed
    text: Customer may provide input to the AI Agent (“Input”) and receive output from the Agent based on the Input (“Output”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://montycloud.com/llms.txt
    x-probed: https://montycloud.com
  train_ai:
    stance: prohibited
    text: Neither MontyCloud nor its Service Providers will use any Customer Data to train any foundational AI model used to provide the Agent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MontyCloud
provenance_date: '2026-11-10'
provider_name: MontyCloud
provider_slug: montycloud
slug: montycloud-ai-preferences
source_date: '2026-11-10'
source_filename: montycloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://montycloud.com/wp-content/uploads/2025/10/2026.08-MontyCloud-Subscription-Terms.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MontyCloud\naid: montycloud\nurl: https://montycloud.com/wp-content/uploads/2025/10/2026.08-MontyCloud-Subscription-Terms.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Neither MontyCloud nor its Service Providers will use any Customer Data to train any foundational AI model\n    used to provide the Agent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer may provide input to the AI Agent (“Input”) and receive output from the Agent based on the Input\n    (“Output”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://montycloud.com/llms.txt\n  x-probed: https://montycloud.com\n"
source_yaml_url: https://artifacts.apis.io/montycloud/ai-preferences/montycloud-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from MontyCloud's own page on 2026-11-10.
synthetic: false
tags:
- Cloud
- Cloud Operations
- Amazon Web Services
- Managed Service Providers
- Governance
- Compliance
- Cost Management
- Artificial Intelligence
- Agents
- MCP
- Multi-Tenant
- Infrastructure
---
