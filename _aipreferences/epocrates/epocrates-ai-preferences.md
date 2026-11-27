---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access the Services by any means other than through the interface that is provided by us for use in accessing the Services.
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
    llms_txt_url: null
    x-probed: https://www.epocrates.com
  train_ai:
    stance: prohibited
    text: unauthorized use of Epocrates Data for training, developing, or improving large language models (LLMs) or any artificial intelligence (AI) systems is strictly prohibited.
  train_genai:
    stance: prohibited
    text: By accessing or using this website, you agree not to use Epocrates Data for training or development of LLMs or AI systems without express written permission from epocrates.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Epocrates
provenance_date: '2026-11-09'
provider_name: Epocrates
provider_slug: epocrates
slug: epocrates-ai-preferences
source_date: '2026-11-09'
source_filename: epocrates-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.epocrates.com/discover/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Epocrates\naid: epocrates\nurl: https://www.epocrates.com/discover/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: unauthorized use of Epocrates Data for training, developing, or improving large language models (LLMs) or\n    any artificial intelligence (AI) systems is strictly prohibited.\ntrain_genai:\n  stance: prohibited\n  text: By accessing or using this website, you agree not to use Epocrates Data for training or development of LLMs\n    or AI systems without express written permission from epocrates.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n \
  \ stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access the Services by any means other than through the interface that is provided by us\n    for use in accessing the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.epocrates.com\n"
source_yaml_url: https://artifacts.apis.io/epocrates/ai-preferences/epocrates-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Epocrates's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Medical Reference
- Drug Database
- Clinical Decision Support
- Drug Interactions
- Mobile App
- Athenahealth
---
