---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to access the Services other than through our documented APIs, CLI, MCP tools, integrations, or other expressly authorised access methods;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services use artificial intelligence models from third-party providers (including OpenAI, Anthropic, and others) to analyze errors and generate code fixes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aient.ai/llms.txt
    x-probed: https://aient.ai
  train_ai:
    stance: conditional
    text: Use anonymised trace material, examples and derived insights to improve prompts, the harness and ML capabilities, subject to Section 6.4
  train_genai:
    stance: conditional
    text: This permission does not authorise training general-purpose model weights on your personal data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aient
provenance_date: '2026-11-09'
provider_name: Aient
provider_slug: aient-ai
slug: aient-ai-ai-preferences
source_date: '2026-11-09'
source_filename: aient-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aient.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aient\naid: aient-ai\nurl: https://aient.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use anonymised trace material, examples and derived insights to improve prompts, the harness and ML capabilities,\n    subject to Section 6.4\ntrain_genai:\n  stance: conditional\n  text: This permission does not authorise training general-purpose model weights on your personal data.\nai_use:\n  stance: allowed\n  text: The Services use artificial intelligence models from third-party providers (including OpenAI, Anthropic,\n    and others) to analyze errors and generate code fixes.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to access the Services other than through our documented APIs, CLI, MCP tools, integrations,\n    or other expressly authorised access methods;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aient.ai/llms.txt\n  x-probed: https://aient.ai\n"
source_yaml_url: https://artifacts.apis.io/aient-ai/ai-preferences/aient-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Aient's own page on 2026-11-09.
synthetic: false
tags:
- AI SRE
- Automated Fixes
- DevOps
---
