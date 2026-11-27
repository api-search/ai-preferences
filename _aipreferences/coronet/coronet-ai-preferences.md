---
api_specs:
- filename: coronet-webhooks-asyncapi.yml
  format: yaml
  label: Coro Public API
  slug: coro-public-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/coronet/asyncapi/coronet-webhooks-asyncapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (xi) use any automated means, including bots, scripts or agents, to access or use the Platform in a manner that circumvents applicable account, access or usage limitations or otherwise interferes with the proper operation of the Platform;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: If you use the AI Features, you hereby permit Coro to process your Data (as defined below) for such purposes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.coro.net/llms.txt
    x-probed: https://www.coro.net
  train_ai:
    stance: prohibited
    text: Coro does not permit third-party providers to use data submitted to the AI Features (“ Input ”) to train or improve their foundation or large language models.
  train_genai:
    stance: prohibited
    text: Coro does not permit third-party providers to use data submitted to the AI Features (“ Input ”) to train or improve their foundation or large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CoroNet
provenance_date: '2026-11-09'
provider_name: CoroNet
provider_slug: coronet
slug: coronet-ai-preferences
source_date: '2026-11-09'
source_filename: coronet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coro.net/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CoroNet\naid: coronet\nurl: https://www.coro.net/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Coro does not permit third-party providers to use data submitted to the AI Features (“ Input ”) to train\n    or improve their foundation or large language models.\ntrain_genai:\n  stance: prohibited\n  text: Coro does not permit third-party providers to use data submitted to the AI Features (“ Input ”) to train\n    or improve their foundation or large language models.\nai_use:\n  stance: allowed\n  text: If you use the AI Features, you hereby permit Coro to process your Data (as\
  \ defined below) for such purposes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (xi) use any automated means, including bots, scripts or agents, to access or use the Platform in a manner\n    that circumvents applicable account, access or usage limitations or otherwise interferes with the proper operation\n    of the Platform;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.coro.net/llms.txt\n  x-probed: https://www.coro.net\n"
source_yaml_url: https://artifacts.apis.io/coronet/ai-preferences/coronet-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from CoroNet's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Cybersecurity
- Security
- Endpoint Security
- Email Security
- Network Security
- Cloud Security
- Managed Service Providers
- Compliance
- Webhook
---
