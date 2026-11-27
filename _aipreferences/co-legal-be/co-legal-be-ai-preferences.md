---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Ze biedt alleen-lezen tools
  agent_onboarding:
    stance: allowed
    text: U hebt geen account nodig, we plaatsen geen cookies en we vragen geen API-sleutel.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: De MCP-server is een publieke, anonieme koppeling voor AI-assistenten zoals Claude en ChatGPT.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://co-legal.be/llms.txt
    x-probed: https://co-legal.be
  train_ai:
    stance: prohibited
    text: We verkopen geen gegevens en gebruiken ze niet voor advertenties of om een model te trainen.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Co-Legal
provenance_date: '2026-11-09'
provider_name: Co-Legal
provider_slug: co-legal-be
slug: co-legal-be-ai-preferences
source_date: '2026-11-09'
source_filename: co-legal-be-ai-preferences.yml
source_heading: AI Preferences
source_page: https://co-legal.be/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Co-Legal\naid: co-legal-be\nurl: https://co-legal.be/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We verkopen geen gegevens en gebruiken ze niet voor advertenties of om een model te trainen.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: De MCP-server is een publieke, anonieme koppeling voor AI-assistenten zoals Claude en ChatGPT.\nagent_onboarding:\n  stance: allowed\n  text: U hebt geen account nodig, we plaatsen geen cookies en we vragen geen API-sleutel.\nagent_actions:\n  stance: allowed\n  text: Ze biedt alleen-lezen tools\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://co-legal.be/llms.txt\n  x-probed: https://co-legal.be\n"
source_yaml_url: https://artifacts.apis.io/co-legal-be/ai-preferences/co-legal-be-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Co-Legal's own page on 2026-11-09.
synthetic: false
tags:
- Legal
- Legal Research
- Tax
- Case Law
- Legislation
- Company Registry
- VAT Validation
- Belgium
- Netherlands
- European Union
- A2A
- MCP
- Agent-Native
- Artificial Intelligence
- Legal Tech
---
