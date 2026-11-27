---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any AI agent, bot, crawler, or automated system to access, scrape, crawl, harvest, or collect data from the Service, whether or not it is capable of accepting these Terms of Use
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: use the Service, or any content, records, family tree data, Traits information, Ethnicity Estimate, or other output obtained from the Service, to train, develop, improve, or operate any artificial intelligence model, machine learning system, large language model, or similar technology, except as expressly authorized by us in writing
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://genomelink.io/llms.txt
    x-probed: https://genomelink.io
  train_ai:
    stance: conditional
    text: If you prefer your information not be used to develop or improve our AI features, you may opt out by submitting a request at https://privacy.genomelink.io/privacy-request.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AWAKENS
provenance_date: '2026-11-09'
provider_name: AWAKENS
provider_slug: awakens
slug: awakens-ai-preferences
source_date: '2026-11-09'
source_filename: awakens-ai-preferences.yml
source_heading: AI Preferences
source_page: https://genomelink.io/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AWAKENS\naid: awakens\nurl: https://genomelink.io/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: If you prefer your information not be used to develop or improve our AI features, you may opt out by submitting\n    a request at https://privacy.genomelink.io/privacy-request.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: use the Service, or any content, records, family tree data, Traits information, Ethnicity Estimate, or other\n    output obtained from the Service, to train, develop, improve, or operate any\
  \ artificial intelligence model,\n    machine learning system, large language model, or similar technology, except as expressly authorized by us in\n    writing\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any AI agent, bot, crawler, or automated system to access, scrape, crawl, harvest, or collect data from\n    the Service, whether or not it is capable of accepting these Terms of Use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://genomelink.io/llms.txt\n  x-probed: https://genomelink.io\n"
source_yaml_url: https://artifacts.apis.io/awakens/ai-preferences/awakens-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AWAKENS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Genomics
- DNA
- Bioinformatics
- Health
- Consumer Genetics
- Ancestry
- OAuth
- Personal Genomics
- Authentication
---
