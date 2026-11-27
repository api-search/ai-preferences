---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Platform or SDK (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools) other than software or Platform or SDK features provided by Raindrop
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
    llms_txt_url: https://www.raindrop.ai/llms.txt
    x-probed: https://www.raindrop.ai
  train_ai:
    stance: conditional
    text: Raindrop may use Your Data to train or fine-tune machine learning or artificial intelligence models solely for your benefit and use.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Raindrop
provenance_date: '2026-11-10'
provider_name: Raindrop
provider_slug: raindrop
slug: raindrop-ai-preferences
source_date: '2026-11-10'
source_filename: raindrop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.raindrop.ai/docs/security/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Raindrop\naid: raindrop\nurl: https://www.raindrop.ai/docs/security/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Raindrop may use Your Data to train or fine-tune machine learning or artificial intelligence models solely\n    for your benefit and use.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Platform or SDK (or download any data or content contained therein or transmitted thereby)\n    through the use\
  \ of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools) other than software or Platform or SDK features provided by Raindrop\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.raindrop.ai/llms.txt\n  x-probed: https://www.raindrop.ai\n"
source_yaml_url: https://artifacts.apis.io/raindrop/ai-preferences/raindrop-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Raindrop's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Observability
- Monitoring
- LLMOps
- Developer Tools
- Tracing
---
