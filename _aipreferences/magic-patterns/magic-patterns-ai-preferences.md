---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Services by any means other than by using the interfaces provided for your authorized use by Magic Patterns (for example, “scraping”)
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
    llms_txt_url: https://www.magicpatterns.com/docs/llms.txt
    x-probed: https://magicpatterns.com
  train_ai:
    stance: conditional
    text: 'Unless you have a Free Plan: (1) Magic Patterns shall not use, retain, or access any user-provided content or User Generated Content for the purposes of training, fine-tuning, or improving any machine learning models, algorithms, or artificial intelligence systems'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Magic Patterns
provenance_date: '2026-11-10'
provider_name: Magic Patterns
provider_slug: magic-patterns
slug: magic-patterns-ai-preferences
source_date: '2026-11-10'
source_filename: magic-patterns-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.magicpatterns.com/docs/documentation/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Magic Patterns\naid: magic-patterns\nurl: https://www.magicpatterns.com/docs/documentation/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Unless you have a Free Plan: (1) Magic Patterns shall not use, retain, or access any user-provided content\n    or User Generated Content for the purposes of training, fine-tuning, or improving any machine learning models,\n    algorithms, or artificial intelligence systems'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n \
  \ stance: prohibited\n  text: access or search the Services by any means other than by using the interfaces provided for your authorized\n    use by Magic Patterns (for example, “scraping”)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.magicpatterns.com/docs/llms.txt\n  x-probed: https://magicpatterns.com\n"
source_yaml_url: https://artifacts.apis.io/magic-patterns/ai-preferences/magic-patterns-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Magic Patterns's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Prompt Engineering
- Collaboration
- Software-as-a-Service
---
