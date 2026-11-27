---
api_specs:
- filename: evermuse-ingestion-api-openapi.yml
  format: yaml
  label: Evermuse Ingestion API
  slug: evermuse-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermuse/openapi/evermuse-ingestion-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Service by automated means except through documented interfaces
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Service uses artificial intelligence and machine-learning technologies, including models provided by third-party providers engaged as sub-processors and identified at evermuse.com/data-subprocessors.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://evermuse.com
  train_ai:
    stance: prohibited
    text: Evermuse will not use Customer Data to train, fine-tune, or otherwise develop any foundation, generative, or other machine-learning model for the benefit of any third party or for Evermuse’s general model development, and Evermuse does not train its own models on Customer Data.
  train_genai:
    stance: prohibited
    text: Evermuse will not use Customer Data to train, fine-tune, or otherwise develop any foundation, generative, or other machine-learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Evermuse
provenance_date: '2026-11-09'
provider_name: Evermuse
provider_slug: evermuse
slug: evermuse-ai-preferences
source_date: '2026-11-09'
source_filename: evermuse-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.evermuse.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Evermuse\naid: evermuse\nurl: https://www.evermuse.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Evermuse will not use Customer Data to train, fine-tune, or otherwise develop any foundation, generative,\n    or other machine-learning model for the benefit of any third party or for Evermuse’s general model development,\n    and Evermuse does not train its own models on Customer Data.\ntrain_genai:\n  stance: prohibited\n  text: Evermuse will not use Customer Data to train, fine-tune, or otherwise develop any foundation, generative,\n    or other machine-learning model\nai_use:\n\
  \  stance: conditional\n  text: The Service uses artificial intelligence and machine-learning technologies, including models provided by\n    third-party providers engaged as sub-processors and identified at evermuse.com/data-subprocessors.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Service by automated means except through documented interfaces\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://evermuse.com\n"
source_yaml_url: https://artifacts.apis.io/evermuse/ai-preferences/evermuse-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Evermuse's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Product Management
- Customer Feedback
- Voice of Customer
- Artificial Intelligence
- Data Ingestion
- Product Analytics
- MCP
- Developer Tools
---
