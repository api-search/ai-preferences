---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Platform or Company’s systems via any means other than through the interface provided by the Company, or via automated means, including by crawling, scraping, caching or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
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
    llms_txt_url: https://www.caimera.ai/llms.txt
    x-probed: https://www.caimera.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: conditional
    text: On free plans, Caimera may use Inputs and Outputs to train, develop and improve its models and services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Caimera
provenance_date: '2026-11-09'
provider_name: Caimera
provider_slug: caimera-ai
slug: caimera-ai-ai-preferences
source_date: '2026-11-09'
source_filename: caimera-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.caimera.ai/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caimera\naid: caimera-ai\nurl: https://www.caimera.ai/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: conditional\n  text: On free plans, Caimera may use Inputs and Outputs to train, develop and improve its models and services.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: access the Platform or Company’s systems via any means other than through the interface provided by the\n    Company,\
  \ or via automated means, including by crawling, scraping, caching or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.caimera.ai/llms.txt\n  x-probed: https://www.caimera.ai\n"
source_yaml_url: https://artifacts.apis.io/caimera-ai/ai-preferences/caimera-ai-ai-preferences.yml
stated_fields:
- train_genai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Caimera's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Fashion
- Visual-Production
- Platform
- Image Generation
---
