---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: the AI agents you connect can read from and write to over the Model Context Protocol (MCP)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: brainattic can be used through third-party AI clients such as Claude, ChatGPT, or Mistral
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://brainattic.ai/llms.txt
    x-probed: https://brainattic.ai
  train_ai:
    stance: prohibited
    text: FSS does not use Customer Content to train third-party AI models or for advertising.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: brainattic
provenance_date: '2026-11-09'
provider_name: brainattic
provider_slug: brainattic-ai
slug: brainattic-ai-ai-preferences
source_date: '2026-11-09'
source_filename: brainattic-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brainattic.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: brainattic\naid: brainattic-ai\nurl: https://brainattic.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: FSS does not use Customer Content to train third-party AI models or for advertising.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: brainattic can be used through third-party AI clients such as Claude, ChatGPT, or Mistral\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: the AI agents you connect can read from and write to over the Model Context Protocol (MCP)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brainattic.ai/llms.txt\n  x-probed: https://brainattic.ai\n"
source_yaml_url: https://artifacts.apis.io/brainattic-ai/ai-preferences/brainattic-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from brainattic's own page on 2026-11-09.
synthetic: false
tags:
- Knowledge Base
- Artificial Intelligence
- Enterprise
- Governance
- MCP
- Company
---
