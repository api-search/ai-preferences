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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://dl.acm.org
  train_ai:
    stance: conditional
    text: the selection of a CC-BY License is generally perceived to provide LLMs with more freedom to train on content online without obtaining the creators' or copyright holders' explicit permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ACM Digital Library
provenance_date: '2026-11-09'
provider_name: ACM Digital Library
provider_slug: acm
slug: acm-ai-preferences
source_date: '2026-11-09'
source_filename: acm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.acm.org/publications/policies/publication-rights-and-licensing-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ACM Digital Library\naid: acm\nurl: https://www.acm.org/publications/policies/publication-rights-and-licensing-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: the selection of a CC-BY License is generally perceived to provide LLMs with more freedom to train on content\n    online without obtaining the creators' or copyright holders' explicit permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dl.acm.org\n"
source_yaml_url: https://artifacts.apis.io/acm/ai-preferences/acm-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ACM Digital Library's own page on 2026-11-09.
synthetic: false
tags:
- Academic
- Bibliographic Records
- Citations
- Computing
- Conference Proceedings
- DOI
- Digital Library
- Journals
- Metadata
- Open Access
- Publications
- Research
- Scholarly
---
