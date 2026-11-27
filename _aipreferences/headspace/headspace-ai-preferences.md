---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not engage in any automated use of the system, such as using scripts to alter our content.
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
    llms_txt_url: https://www.headspace.com/llms.txt
    x-probed: https://www.headspace.com
  train_ai:
    stance: prohibited
    text: use any automated tools or systems to extract, collect, or analyze data or content from the Products or Services for any purpose, including training machine learning models or large language models (LLMs) without the express written consent of Headspace
  train_genai:
    stance: prohibited
    text: use any automated tools or systems to extract, collect, or analyze data or content from the Products or Services for any purpose, including training machine learning models or large language models (LLMs) without the express written consent of Headspace
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Headspace
provenance_date: '2026-11-09'
provider_name: Headspace
provider_slug: headspace
slug: headspace-ai-preferences
source_date: '2026-11-09'
source_filename: headspace-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.headspace.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Headspace\naid: headspace\nurl: https://www.headspace.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any automated tools or systems to extract, collect, or analyze data or content from the Products or\n    Services for any purpose, including training machine learning models or large language models (LLMs) without\n    the express written consent of Headspace\ntrain_genai:\n  stance: prohibited\n  text: use any automated tools or systems to extract, collect, or analyze data or content from the Products or\n    Services for any purpose, including\
  \ training machine learning models or large language models (LLMs) without\n    the express written consent of Headspace\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not engage in any automated use of the system, such as using scripts to alter our content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.headspace.com/llms.txt\n  x-probed: https://www.headspace.com\n"
source_yaml_url: https://artifacts.apis.io/headspace/ai-preferences/headspace-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Headspace's own page on 2026-11-09.
synthetic: false
tags:
- Mental Health
- Meditation
- Sleep
- Mindfulness
- Therapy
- Coaching
- Psychiatry
- EAP
- Consumer
- B2B
- Wellness
---
