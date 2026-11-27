---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: permit, instruct or assist any other person or any AI System to do any of the acts in paragraphs (a) to (g)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Licensee and the User may use AI Systems to help them use the Software for the purposes permitted by Clause 3.1, for example to configure a crawl, interpret Outputs or troubleshoot an issue
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.screamingfrog.co.uk
  train_ai:
    stance: conditional
    text: to design, develop, train, improve or market a Competing Product, or to assist any third party to do so
  train_genai:
    stance: conditional
    text: use the Software, the Documentation or the Outputs to train, fine-tune or ground an AI System that is, or is intended to be, a Competing Product or a component of one
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Screaming Frog
provenance_date: '2026-11-10'
provider_name: Screaming Frog
provider_slug: screaming-frog
slug: screaming-frog-ai-preferences
source_date: '2026-11-10'
source_filename: screaming-frog-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.screamingfrog.co.uk/seo-spider/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Screaming Frog\naid: screaming-frog\nurl: https://www.screamingfrog.co.uk/seo-spider/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to design, develop, train, improve or market a Competing Product, or to assist any third party to do so\ntrain_genai:\n  stance: conditional\n  text: use the Software, the Documentation or the Outputs to train, fine-tune or ground an AI System that is, or\n    is intended to be, a Competing Product or a component of one\nai_use:\n  stance: allowed\n  text: The Licensee and the User may use AI Systems to help them use the Software for the\
  \ purposes permitted by\n    Clause 3.1, for example to configure a crawl, interpret Outputs or troubleshoot an issue\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: permit, instruct or assist any other person or any AI System to do any of the acts in paragraphs (a) to\n    (g)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.screamingfrog.co.uk\n"
source_yaml_url: https://artifacts.apis.io/screaming-frog/ai-preferences/screaming-frog-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Screaming Frog's own page on 2026-11-10.
synthetic: false
tags:
- SEO
- Website Crawler
- Technical Audit
- Marketing
- Analytics
- MCP
- Agents
- Desktop Software
- Command Line
---
