---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, harvest, or use automated means to extract data from the Site beyond ordinary browsing and standard search-engine indexing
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
    llms_txt_url: https://builtai.co/llms.txt
    x-probed: https://www.builtai.co
  train_ai:
    stance: prohibited
    text: copy our content to train machine-learning models without our prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Built AI
provenance_date: '2026-11-09'
provider_name: Built AI
provider_slug: built-ai
slug: built-ai-ai-preferences
source_date: '2026-11-09'
source_filename: built-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://builtai.co/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Built AI\naid: built-ai\nurl: https://builtai.co/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: copy our content to train machine-learning models without our prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, harvest, or use automated means to extract data from the Site beyond ordinary browsing and standard\n    search-engine indexing\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://builtai.co/llms.txt\n  x-probed: https://www.builtai.co\n"
source_yaml_url: https://artifacts.apis.io/built-ai/ai-preferences/built-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Built AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- Artificial Intelligence
- Platform
- Institutional
---
