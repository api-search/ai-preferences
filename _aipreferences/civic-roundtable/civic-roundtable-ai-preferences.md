---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to download or scrape data from the Community Platform, directly or indirectly, except for Internet search engines (e.g., Google) and non-commercial public archives (e.g., archive.org) that comply with our robots.txt file
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: includes the right for Roundtable to process Your Content using AI Features, including through retrieval-augmented generation and similar techniques
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.civicroundtable.com
  train_ai:
    stance: prohibited
    text: Roundtable does not use Your Content, Other User Content, or personal information to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Civic Roundtable
provenance_date: '2026-11-09'
provider_name: Civic Roundtable
provider_slug: civic-roundtable
slug: civic-roundtable-ai-preferences
source_date: '2026-11-09'
source_filename: civic-roundtable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.civicroundtable.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Civic Roundtable\naid: civic-roundtable\nurl: https://www.civicroundtable.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Roundtable does not use Your Content, Other User Content, or personal information to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: includes the right for Roundtable to process Your Content using AI Features, including through retrieval-augmented\n    generation and similar techniques\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n \
  \ text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to\n    download or scrape data from the Community Platform, directly or indirectly, except for Internet search engines\n    (e.g., Google) and non-commercial public archives (e.g., archive.org) that comply with our robots.txt file\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.civicroundtable.com\n"
source_yaml_url: https://artifacts.apis.io/civic-roundtable/ai-preferences/civic-roundtable-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Civic Roundtable's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Government
- GovTech
- Public Sector
- Government Operations
- Collaboration
- Knowledge Management
- CRM
- Civic
---
