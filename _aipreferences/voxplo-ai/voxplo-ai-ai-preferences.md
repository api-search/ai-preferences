---
api_specs:
- filename: voxplo-ai-agent-api-openapi.yml
  format: yaml
  label: Voxplo Agent API
  slug: voxplo-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxplo-ai/openapi/voxplo-ai-agent-api-openapi.yml
claim_count: 2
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
    text: It converts speech to text, sends that text to a large language model, and speaks the reply back using text-to-speech, over a VoIP telephone connection.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.voxplo.ai/llms.txt
    x-probed: https://voxplo.ai
  train_ai:
    stance: conditional
    text: We do not sell your data, and we do not use your call content to train third-party AI models for unrelated purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Voxplo
provenance_date: '2026-11-10'
provider_name: Voxplo
provider_slug: voxplo-ai
slug: voxplo-ai-ai-preferences
source_date: '2026-11-10'
source_filename: voxplo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.voxplo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Voxplo\naid: voxplo-ai\nurl: https://www.voxplo.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not sell your data, and we do not use your call content to train third-party AI models for unrelated\n    purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: It converts speech to text, sends that text to a large language model, and speaks the reply back using text-to-speech,\n    over a VoIP telephone connection.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.voxplo.ai/llms.txt\n  x-probed: https://voxplo.ai\n"
source_yaml_url: https://artifacts.apis.io/voxplo-ai/ai-preferences/voxplo-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Voxplo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice
- MCP
---
