---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to copy/collect CL content via robots, spiders, scripts, scrapers, crawlers, or any automated or manual equivalent (e.g., by hand).
  agent_onboarding:
    stance: conditional
    text: Unless licensed by us in a separate written or electronic agreement, you agree not to use or provide software (except our App and general purpose web browsers and email clients) or services that interact or interoperate with CL, e.g. for downloading, uploading, creating/accessing/using an account, posting, flagging, emailing, searching, or mobile use.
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
    x-probed: https://www.craigslist.org
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Craigslist
provenance_date: '2026-11-09'
provider_name: Craigslist
provider_slug: craigslist
slug: craigslist-ai-preferences
source_date: '2026-11-09'
source_filename: craigslist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.craigslist.org/about/terms.of.use/en
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Craigslist\naid: craigslist\nurl: https://www.craigslist.org/about/terms.of.use/en\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Unless licensed by us in a separate written or electronic agreement, you agree not to use or provide software\n    (except our App and general purpose web browsers and email clients) or services that interact or interoperate\n    with CL, e.g. for downloading, uploading, creating/accessing/using an account, posting,\
  \ flagging, emailing,\n    searching, or mobile use.\nagent_actions:\n  stance: prohibited\n  text: You agree not to copy/collect CL content via robots, spiders, scripts, scrapers, crawlers, or any automated\n    or manual equivalent (e.g., by hand).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.craigslist.org\n"
source_yaml_url: https://artifacts.apis.io/craigslist/ai-preferences/craigslist-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Craigslist's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Classifieds
- Marketplace
- Job
- Housing
- Community
---
