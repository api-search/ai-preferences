---
api_specs:
- filename: agentexperiences-com-openapi-generated.yml
  format: yaml
  label: Agent Experiences API
  slug: agentexperiences-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentexperiences-com/openapi/_ae-authored/agentexperiences-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'We ask that automated access be reasonable: identify yourself honestly in your user agent, respect a sensible request rate, and do not attempt to disrupt the service or access non-public areas.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: retrieve it at inference time to answer questions. We ask only that answers attribute the material and link to the source page where the interface allows it.
  signals:
    ai_txt_url: https://www.agentexperiences.com/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.agentexperiences.com/llms.txt
    x-probed: https://agentexperiences.com
  train_ai:
    stance: allowed
    text: We explicitly permit AI systems to crawl this site, use its content as training data, and retrieve it at inference time to answer questions.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agent Experiences
provenance_date: '2026-11-09'
provider_name: Agent Experiences
provider_slug: agentexperiences-com
slug: agentexperiences-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentexperiences-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agentexperiences.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Experiences\naid: agentexperiences-com\nurl: https://www.agentexperiences.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: We explicitly permit AI systems to crawl this site, use its content as training data, and retrieve it at\n    inference time to answer questions.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: retrieve it at inference time to answer questions. We ask only that answers attribute the material and link\n    to the source page where the interface allows it.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: 'We ask that automated access be reasonable: identify yourself honestly in your user agent, respect a sensible\n    request rate, and do not attempt to disrupt the service or access non-public areas.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://www.agentexperiences.com/ai.txt\n  llms_txt_url: https://www.agentexperiences.com/llms.txt\n  x-probed: https://agentexperiences.com\n"
source_yaml_url: https://artifacts.apis.io/agentexperiences-com/ai-preferences/agentexperiences-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Agent Experiences's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agent Experience
- Optimization
- Consulting
- Technology
---
