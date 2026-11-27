---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to otherwise obtain, scrape or distill any logic, algorithm or AI model contained within the DepthFirst Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the DepthFirst Services, including the Reports and Sample Code, are generated through the use of machine learning and general artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://depthfirst.com
  train_ai:
    stance: conditional
    text: the Customer Materials and the Customer Output will not be used to train any artificial intelligence product or service, including any component of the DepthFirst Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: depthfirst
provenance_date: '2026-11-09'
provider_name: depthfirst
provider_slug: depthfirst
slug: depthfirst-ai-preferences
source_date: '2026-11-09'
source_filename: depthfirst-ai-preferences.yml
source_heading: AI Preferences
source_page: https://depthfirst.com/legal/terms-of-service-2026-01-30
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: depthfirst\naid: depthfirst\nurl: https://depthfirst.com/legal/terms-of-service-2026-01-30\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: the Customer Materials and the Customer Output will not be used to train any artificial intelligence product\n    or service, including any component of the DepthFirst Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the DepthFirst Services, including the Reports and Sample Code, are generated through the use of machine\n    learning and general artificial intelligence\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: to otherwise obtain, scrape or distill any logic, algorithm or AI model contained within the DepthFirst\n    Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://depthfirst.com\n"
source_yaml_url: https://artifacts.apis.io/depthfirst/ai-preferences/depthfirst-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from depthfirst's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Application Security
- Cybersecurity
- DevSecOps
- Artificial Intelligence
- AI Agents
- Vulnerability Management
- Supply Chain Security
---
