---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not access the Service using any robot, spider, scraper, or other automated means for any purpose without our express written permission.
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
    llms_txt_url: https://www.educative.io/llms.txt
    x-probed: https://www.educative.io
  train_ai:
    stance: conditional
    text: By inputting code or text into the Service's interactive environments, you grant Educative a license to use this anonymized data to improve our machine learning models and service performance. However, we will not use your proprietary or private code repositories linked via external integrations (e.g., GitHub) for model training without your explicit consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Educative
provenance_date: '2026-11-09'
provider_name: Educative
provider_slug: educative
slug: educative-ai-preferences
source_date: '2026-11-09'
source_filename: educative-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.educative.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Educative\naid: educative\nurl: https://www.educative.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By inputting code or text into the Service's interactive environments, you grant Educative a license to\n    use this anonymized data to improve our machine learning models and service performance. However, we will not\n    use your proprietary or private code repositories linked via external integrations (e.g., GitHub) for model\n    training without your explicit consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not access the Service using any robot, spider, scraper, or other automated means for any purpose\n    without our express written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.educative.io/llms.txt\n  x-probed: https://www.educative.io\n"
source_yaml_url: https://artifacts.apis.io/educative/ai-preferences/educative-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Educative's own page on 2026-11-09.
synthetic: false
tags:
- Courses
- Education
- Learning
- E-Learning
- Developer Training
- Interview Preparation
- EdTech
---
