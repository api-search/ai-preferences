---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (e) bypass, hack or breach any security device or protection used by the Services or access or use the Services, with or without automated means (such as scrape, crawl or spider);
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may process Customer Data and Candidate Data using artificial intelligence models, tools, or systems, including large language models, solely for the purpose of providing the features and functionality of the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.testgorilla.com
  train_ai:
    stance: conditional
    text: We shall not, and shall ensure that our Affiliates and authorized sub-processors do not, use Customer Data and Candidate Data to train, retrain, fine-tune, or otherwise improve any generative artificial intelligence model, large language model, or similar foundational model.
  train_genai:
    stance: prohibited
    text: We shall not, and shall ensure that our Affiliates and authorized sub-processors do not, use Customer Data and Candidate Data to train, retrain, fine-tune, or otherwise improve any generative artificial intelligence model, large language model, or similar foundational model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TestGorilla
provenance_date: '2026-11-10'
provider_name: TestGorilla
provider_slug: testgorilla
slug: testgorilla-ai-preferences
source_date: '2026-11-10'
source_filename: testgorilla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.testgorilla.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TestGorilla\naid: testgorilla\nurl: https://www.testgorilla.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We shall not, and shall ensure that our Affiliates and authorized sub-processors do not, use Customer Data\n    and Candidate Data to train, retrain, fine-tune, or otherwise improve any generative artificial intelligence\n    model, large language model, or similar foundational model.\ntrain_genai:\n  stance: prohibited\n  text: We shall not, and shall ensure that our Affiliates and authorized sub-processors do not, use Customer Data\n    and Candidate Data to train,\
  \ retrain, fine-tune, or otherwise improve any generative artificial intelligence\n    model, large language model, or similar foundational model.\nai_use:\n  stance: conditional\n  text: We may process Customer Data and Candidate Data using artificial intelligence models, tools, or systems,\n    including large language models, solely for the purpose of providing the features and functionality of the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (e) bypass, hack or breach any security device or protection used by the Services or access or use the Services,\n    with or without automated means (such as scrape, crawl or spider);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.testgorilla.com\n"
source_yaml_url: https://artifacts.apis.io/testgorilla/ai-preferences/testgorilla-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from TestGorilla's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Hiring
- Recruiting
- Talent Assessment
- Skills Testing
- Pre-Employment Testing
- Human Resources
- AI Interviews
---
