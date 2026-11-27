---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: accessing (or attempting to access) the Website, Services, Apps and Related Software, including any content or data therein through any automated means (including use of any script or web crawler, page-scrape, spider, data mining or extraction tool, robot, index, Internet agent or other automatic device
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI tools and any content, output, prediction, recommendation, or decision generated using them (collectively, “AI Output”) are inherently unpredictable and may be inaccurate
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://happy.co/llms.txt
    x-probed: https://happy.co
  train_ai:
    stance: conditional
    text: To the extent consistent with applicable law (including privacy laws), we and our third-party AI providers may use data, including data you provide or that is generated through your use of the Services Suite, to develop, train, and improve AI models and related technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HappyCo
provenance_date: '2026-11-09'
provider_name: HappyCo
provider_slug: happyco
slug: happyco-ai-preferences
source_date: '2026-11-09'
source_filename: happyco-ai-preferences.yml
source_heading: AI Preferences
source_page: https://happy.co/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HappyCo\naid: happyco\nurl: https://happy.co/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To the extent consistent with applicable law (including privacy laws), we and our third-party AI providers\n    may use data, including data you provide or that is generated through your use of the Services Suite, to develop,\n    train, and improve AI models and related technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI tools and any content, output, prediction, recommendation, or decision generated using them (collectively,\n\
  \    “AI Output”) are inherently unpredictable and may be inaccurate\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: accessing (or attempting to access) the Website, Services, Apps and Related Software, including any content\n    or data therein through any automated means (including use of any script or web crawler, page-scrape, spider,\n    data mining or extraction tool, robot, index, Internet agent or other automatic device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://happy.co/llms.txt\n  x-probed: https://happy.co\n"
source_yaml_url: https://artifacts.apis.io/happyco/ai-preferences/happyco-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from HappyCo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PropTech
- Real Estate
- Property Management
- Inspection
- Maintenance
- Multifamily
- gRPC
---
