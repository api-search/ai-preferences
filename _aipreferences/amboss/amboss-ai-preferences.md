---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: crawling or scraping, whether manual or automated, or the use of other automated processes (in particular bots, scrapers, and spiders) to view, retrieve, or collect information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: or otherwise feed AMBOSS content into a machine learning or AI model or link it to such a model (e.g. via retrieval-augmented generation)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.amboss.com/llms.txt
    x-probed: https://www.amboss.com
  train_ai:
    stance: prohibited
    text: Using the contents of the AMBOSS Program for text and data mining or the training, validation or improvement of artificial intelligence models, machine learning systems or other automated decision-making technologies is therefore unlawful without the consent of AMBOSS.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AMBOSS
provenance_date: '2026-11-09'
provider_name: AMBOSS
provider_slug: amboss
slug: amboss-ai-preferences
source_date: '2026-11-09'
source_filename: amboss-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.amboss.com/us/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AMBOSS\naid: amboss\nurl: https://www.amboss.com/us/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Using the contents of the AMBOSS Program for text and data mining or the training, validation or improvement\n    of artificial intelligence models, machine learning systems or other automated decision-making technologies\n    is therefore unlawful without the consent of AMBOSS.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: or otherwise feed AMBOSS content into a machine learning or AI model or link it to such a model (e.g. via\n    retrieval-augmented\
  \ generation)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: crawling or scraping, whether manual or automated, or the use of other automated processes (in particular\n    bots, scrapers, and spiders) to view, retrieve, or collect information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.amboss.com/llms.txt\n  x-probed: https://www.amboss.com\n"
source_yaml_url: https://artifacts.apis.io/amboss/ai-preferences/amboss-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AMBOSS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Medical Education
- Medical Knowledge
- Clinical Reference
- Physicians
- EdTech
---
