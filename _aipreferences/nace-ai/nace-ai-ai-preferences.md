---
api_specs:
- filename: nace-ai-health-api-openapi.yml
  format: yaml
  label: Nace Ai Health API
  slug: nace-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nace-ai/openapi/nace-ai-health-api-openapi.yml
- filename: nace-ai-public-api-api-openapi.yml
  format: yaml
  label: Nace Ai Public API
  slug: nace-ai-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nace-ai/openapi/nace-ai-public-api-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: the MCP Client or agent may send Inputs to, and receive Outputs from, the Services using your credentials, and may take actions on your behalf (such as uploading files or consuming credits) without asking you to approve each request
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
    llms_txt_url: https://www.nace.ai/llms.txt
    x-probed: https://nace.ai
  train_ai:
    stance: conditional
    text: We do not use Customer Content to train, fine-tune, evaluate, or improve general-purpose or shared Models, or to create training or evaluation datasets, unless you separately and expressly authorize that use in writing
  train_genai:
    stance: conditional
    text: We do not use Customer Content to train, fine-tune, evaluate, or improve general-purpose or shared Models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nace Ai
provenance_date: '2026-11-10'
provider_name: Nace Ai
provider_slug: nace-ai
slug: nace-ai-ai-preferences
source_date: '2026-11-10'
source_filename: nace-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nace.ai/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nace Ai\naid: nace-ai\nurl: https://www.nace.ai/policies/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Customer Content to train, fine-tune, evaluate, or improve general-purpose or shared Models,\n    or to create training or evaluation datasets, unless you separately and expressly authorize that use in writing\ntrain_genai:\n  stance: conditional\n  text: We do not use Customer Content to train, fine-tune, evaluate, or improve general-purpose or shared Models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: conditional\n  text: the MCP Client or agent may send Inputs to, and receive Outputs from, the Services using your credentials,\n    and may take actions on your behalf (such as uploading files or consuming credits) without asking you to approve\n    each request\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.nace.ai/llms.txt\n  x-probed: https://nace.ai\n"
source_yaml_url: https://artifacts.apis.io/nace-ai/ai-preferences/nace-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Nace Ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Document Intelligence
- Document Processing
- Data Extraction
- OCR
- Machine Learning
- Enterprise Automation
- MCP
---
