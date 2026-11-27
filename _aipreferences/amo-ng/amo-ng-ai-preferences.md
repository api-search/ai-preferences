---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Amo.ng may block, rate-limit, challenge, or restrict abusive traffic, bots, crawlers, scrapers, or activity that appears to misuse the service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Run prompts in AI tools such as ChatGPT, Claude, Gemini, Codex, and similar tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://amo.ng/llms.txt
    x-probed: https://amo.ng
  train_ai:
    stance: prohibited
    text: Automated scraping, bulk harvesting, dataset creation, commercial indexing, model training collection, or large-scale extraction of Amo.ng prompt content is not allowed without written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amo.ng
provenance_date: '2026-11-09'
provider_name: Amo.ng
provider_slug: amo-ng
slug: amo-ng-ai-preferences
source_date: '2026-11-09'
source_filename: amo-ng-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amo.ng/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amo.ng\naid: amo-ng\nurl: https://amo.ng/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Automated scraping, bulk harvesting, dataset creation, commercial indexing, model training collection, or\n    large-scale extraction of Amo.ng prompt content is not allowed without written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Run prompts in AI tools such as ChatGPT, Claude, Gemini, Codex, and similar tools.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Amo.ng may block, rate-limit,\
  \ challenge, or restrict abusive traffic, bots, crawlers, scrapers, or activity\n    that appears to misuse the service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amo.ng/llms.txt\n  x-probed: https://amo.ng\n"
source_yaml_url: https://artifacts.apis.io/amo-ng/ai-preferences/amo-ng-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Amo.ng's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Prompts
- Workflows
- Skills
- Productivity
---
