---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Enclave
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
    llms_txt_url: https://enclave.ai/llms.txt
    x-probed: https://enclave.ai
  train_ai:
    stance: conditional
    text: Enclave may only use Customer Data for the purpose of training and improving the Service with your consent or authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Enclave
provenance_date: '2026-11-09'
provider_name: Enclave
provider_slug: enclave
slug: enclave-ai-preferences
source_date: '2026-11-09'
source_filename: enclave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://enclave.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Enclave\naid: enclave\nurl: https://enclave.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Enclave may only use Customer Data for the purpose of training and improving the Service with your consent\n    or authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders,\
  \ robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Enclave\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://enclave.ai/llms.txt\n  x-probed: https://enclave.ai\n"
source_yaml_url: https://artifacts.apis.io/enclave/ai-preferences/enclave-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Enclave's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Application Security
- Cloud Security
- Vulnerability Management
- Artificial Intelligence
- AI Agents
- CVE
- DevSecOps
---
