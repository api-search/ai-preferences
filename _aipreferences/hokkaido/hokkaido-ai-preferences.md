---
claim_count: 1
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
    stance: conditional
    text: When using generative AI to assist in grading assignments submitted by students, you must NOT enter any personal or private information of the students since generative AI may store the data entered and output to other users.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.hokudai.ac.jp
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hokkaido University
provenance_date: '2026-11-09'
provider_name: Hokkaido University
provider_slug: hokkaido
slug: hokkaido-ai-preferences
source_date: '2026-11-09'
source_filename: hokkaido-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.open-ed.hokudai.ac.jp/%E6%9C%AA%E5%88%86%E9%A1%9E/31-3.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hokkaido University\naid: hokkaido\nurl: https://www.open-ed.hokudai.ac.jp/%E6%9C%AA%E5%88%86%E9%A1%9E/31-3.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When using generative AI to assist in grading assignments submitted by students, you must NOT enter any\n    personal or private information of the students since generative AI may store the data entered and output to\n    other users.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hokudai.ac.jp\n"
source_yaml_url: https://artifacts.apis.io/hokkaido/ai-preferences/hokkaido-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Hokkaido University's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Higher Education
- University
- Japan
- National University
- Research
- Open Access
- Institutional Repository
- Identity Federation
- Shibboleth
- Research Computing
- Course Catalog
- Persistent Identifiers
---
