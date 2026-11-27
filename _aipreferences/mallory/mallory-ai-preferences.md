---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, bulk download, systematically copy, or store Mallory Data beyond what is reasonably necessary for your permitted use.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Providing Mallory Data as input to an AI tool to perform your internal security operations is permitted if the tool's provider does not retain it to train or improve its models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mallory.ai/llms.txt
    x-probed: https://mallory.ai
  train_ai:
    stance: prohibited
    text: Use Mallory Data to train, fine-tune, or evaluate artificial intelligence or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mallory
provenance_date: '2026-11-10'
provider_name: Mallory
provider_slug: mallory
slug: mallory-ai-preferences
source_date: '2026-11-10'
source_filename: mallory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mallory.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mallory\naid: mallory\nurl: https://mallory.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Mallory Data to train, fine-tune, or evaluate artificial intelligence or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Providing Mallory Data as input to an AI tool to perform your internal security operations is permitted\n    if the tool's provider does not retain it to train or improve its models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, bulk download,\
  \ systematically copy, or store Mallory Data beyond what is reasonably necessary for\n    your permitted use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mallory.ai/llms.txt\n  x-probed: https://mallory.ai\n"
source_yaml_url: https://artifacts.apis.io/mallory/ai-preferences/mallory-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Mallory's own page on 2026-11-10.
synthetic: false
tags:
- Security
- Threat Intelligence
- Artificial Intelligence
- Platform
- Exposure Management
---
