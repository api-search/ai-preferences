---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: allowed
    text: For AI-powered features, your prompts and content may be processed by Chronicle’s internal services and third-party large language models (LLMs)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://chroniclehq.com
  train_ai:
    stance: prohibited
    text: Chronicle does not use your data to train external AI models, and your data is never shared with third-party providers for model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chronicle
provenance_date: '2026-11-09'
provider_name: Chronicle
provider_slug: chronicle
slug: chronicle-ai-preferences
source_date: '2026-11-09'
source_filename: chronicle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chroniclehq.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chronicle\naid: chronicle\nurl: https://chroniclehq.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Chronicle does not use your data to train external AI models, and your data is never shared with third-party\n    providers for model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: For AI-powered features, your prompts and content may be processed by Chronicle’s internal services and\n    third-party large language models (LLMs)\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under\
  \ false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://chroniclehq.com\n"
source_yaml_url: https://artifacts.apis.io/chronicle/ai-preferences/chronicle-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Chronicle's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud Saas
- Presentations
- Artificial Intelligence
- Productivity
- Content Generation
- Agents
- MCP
- Developer API
---
