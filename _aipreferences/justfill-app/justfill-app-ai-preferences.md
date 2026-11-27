---
api_specs:
- filename: justfill-app-openapi-generated.yml
  format: yaml
  label: justfill-app API
  slug: justfill-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justfill-app/openapi/_ae-authored/justfill-app-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use the Service through automated scripts, bots, or other non-human means, except as expressly authorized by JustFill in writing
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by automated methods (bots, scripts, or other automated means) are prohibited and will be terminated immediately.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service uses artificial intelligence (Google Gemini AI) to analyze documents and fill form fields.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://justfill.app/llms.txt
    x-probed: https://justfill.app
  train_ai:
    stance: prohibited
    text: This license does not include the right to use your User Content for AI model training, machine learning, or any purpose beyond providing the Service to you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: justfill-app
provenance_date: '2026-11-09'
provider_name: justfill-app
provider_slug: justfill-app
slug: justfill-app-ai-preferences
source_date: '2026-11-09'
source_filename: justfill-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://justfill.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: justfill-app\naid: justfill-app\nurl: https://justfill.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: This license does not include the right to use your User Content for AI model training, machine learning,\n    or any purpose beyond providing the Service to you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service uses artificial intelligence (Google Gemini AI) to analyze documents and fill form fields.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by automated methods (bots, scripts, or\
  \ other automated means) are prohibited and will\n    be terminated immediately.\nagent_actions:\n  stance: prohibited\n  text: Use the Service through automated scripts, bots, or other non-human means, except as expressly authorized\n    by JustFill in writing\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://justfill.app/llms.txt\n  x-probed: https://justfill.app\n"
source_yaml_url: https://artifacts.apis.io/justfill-app/ai-preferences/justfill-app-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from justfill-app's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- PDF
- Form Filling
- Software-as-a-Service
---
