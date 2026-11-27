---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape, or attempt to extract our detection or grading models.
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
    llms_txt_url: https://www.cardcenteringtool.com/llms.txt
    x-probed: https://www.cardcenteringtool.com
  train_ai:
    stance: prohibited
    text: We do not use your images to train AI models, and we do not share them with third parties beyond the AI model providers used in the analysis pipeline
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Card Centering Tool
provenance_date: '2026-11-09'
provider_name: Card Centering Tool
provider_slug: cardcenteringtool-com
slug: cardcenteringtool-com-ai-preferences
source_date: '2026-11-09'
source_filename: cardcenteringtool-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cardcenteringtool.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Card Centering Tool\naid: cardcenteringtool-com\nurl: https://www.cardcenteringtool.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your images to train AI models, and we do not share them with third parties beyond the AI\n    model providers used in the analysis pipeline\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape, or attempt to extract our detection or grading models.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cardcenteringtool.com/llms.txt\n  x-probed: https://www.cardcenteringtool.com\n"
source_yaml_url: https://artifacts.apis.io/cardcenteringtool-com/ai-preferences/cardcenteringtool-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Card Centering Tool's own page on 2026-11-09.
synthetic: false
tags:
- Cards
- Grading
- Trading Cards
- Marketplace
---
