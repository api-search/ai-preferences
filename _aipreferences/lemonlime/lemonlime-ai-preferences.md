---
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
    stance: allowed
    text: delivers AI-powered search and answers over it
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://lemonlime.com/llms.txt
    x-probed: https://lemonlime.ai
  train_ai:
    stance: prohibited
    text: does not train, fine-tune, or improve LemonLime’s own (or any shared or foundational) AI or machine-learning models on Customer Data
  train_genai:
    stance: prohibited
    text: does not train, fine-tune, or improve LemonLime’s own (or any shared or foundational) AI or machine-learning models on Customer Data
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LemonLime
provenance_date: '2026-11-09'
provider_name: LemonLime
provider_slug: lemonlime
slug: lemonlime-ai-preferences
source_date: '2026-11-09'
source_filename: lemonlime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lemonlime.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LemonLime\naid: lemonlime\nurl: https://lemonlime.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: does not train, fine-tune, or improve LemonLime’s own (or any shared or foundational) AI or machine-learning\n    models on Customer Data\ntrain_genai:\n  stance: prohibited\n  text: does not train, fine-tune, or improve LemonLime’s own (or any shared or foundational) AI or machine-learning\n    models on Customer Data\nai_use:\n  stance: allowed\n  text: delivers AI-powered search and answers over it\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lemonlime.com/llms.txt\n  x-probed: https://lemonlime.ai\n"
source_yaml_url: https://artifacts.apis.io/lemonlime/ai-preferences/lemonlime-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from LemonLime's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Knowledge Management
- AI Agents
- Workflow Automation
- MCP
- Enterprise Software
- Software-as-a-Service
- Y Combinator
---
