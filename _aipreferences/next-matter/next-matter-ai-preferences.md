---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search or create accounts for the Services by any means other than Daizy's publicly supported interfaces (for example, "scraping" or creating accounts in bulk);
  agent_onboarding:
    stance: prohibited
    text: access, search or create accounts for the Services by any means other than Daizy's publicly supported interfaces (for example, "scraping" or creating accounts in bulk);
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
    llms_txt_url: https://nextmatter.com/llms.txt
    x-probed: https://nextmatter.com
  train_ai:
    stance: prohibited
    text: for the purposes of competitive evaluation, research or benchmarking or training of any artificial intelligence model;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Next Matter
provenance_date: '2026-11-10'
provider_name: Next Matter
provider_slug: next-matter
slug: next-matter-ai-preferences
source_date: '2026-11-10'
source_filename: next-matter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nextmatter.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Next Matter\naid: next-matter\nurl: https://nextmatter.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: for the purposes of competitive evaluation, research or benchmarking or training of any artificial intelligence\n    model;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: access, search or create accounts for the Services by any means other than Daizy's publicly supported interfaces\n    (for example, \"scraping\" or creating accounts in bulk);\nagent_actions:\n  stance:\
  \ prohibited\n  text: access, search or create accounts for the Services by any means other than Daizy's publicly supported interfaces\n    (for example, \"scraping\" or creating accounts in bulk);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nextmatter.com/llms.txt\n  x-probed: https://nextmatter.com\n"
source_yaml_url: https://artifacts.apis.io/next-matter/ai-preferences/next-matter-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Next Matter's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Automation
- Workflows
- Integration
- Software-as-a-Service
---
