---
api_specs:
- filename: zurelay-com-openapi-generated.yml
  format: yaml
  label: zurelay-com API
  slug: zurelay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zurelay-com/openapi/_ae-authored/zurelay-com-openapi-generated.yml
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
    text: To generate Outputs, Customer Content is sent to and processed by Infrastructure Providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://zurelay.com/llms.txt
    x-probed: https://zurelay.com
  train_ai:
    stance: prohibited
    text: Zurelay does not use Customer Content to train artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: zurelay-com
provenance_date: '2026-11-10'
provider_name: zurelay-com
provider_slug: zurelay-com
slug: zurelay-com-ai-preferences
source_date: '2026-11-10'
source_filename: zurelay-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zurelay.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: zurelay-com\naid: zurelay-com\nurl: https://zurelay.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Zurelay does not use Customer Content to train artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To generate Outputs, Customer Content is sent to and processed by Infrastructure Providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://zurelay.com/llms.txt\n  x-probed: https://zurelay.com\n"
source_yaml_url: https://artifacts.apis.io/zurelay-com/ai-preferences/zurelay-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from zurelay-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Cloud
- Machine Learning
- Cost-Saving
---
