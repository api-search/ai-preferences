---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain features and functionalities of the Launchmetrics Cloud may be powered by artificial intelligence ("AI") tools and technologies ("AI Tools").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://launchmetrics.com/llms.txt
    x-probed: https://launchmetrics.com
  train_ai:
    stance: prohibited
    text: not to use the Services, and/or process any deliverables, documents or data obtained or generated through the Service, to create, develop, train, or improve any AI models or technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Launchmetrics
provenance_date: '2026-11-09'
provider_name: Launchmetrics
provider_slug: launchmetrics
slug: launchmetrics-ai-preferences
source_date: '2026-11-09'
source_filename: launchmetrics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://connect.launchmetrics.com/Home/en/GeneralTerms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Launchmetrics\naid: launchmetrics\nurl: https://connect.launchmetrics.com/Home/en/GeneralTerms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: not to use the Services, and/or process any deliverables, documents or data obtained or generated through\n    the Service, to create, develop, train, or improve any AI models or technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Certain features and functionalities of the Launchmetrics Cloud may be powered by artificial intelligence\n    (\"AI\") tools and technologies (\"AI Tools\").\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://launchmetrics.com/llms.txt\n  x-probed: https://launchmetrics.com\n"
source_yaml_url: https://artifacts.apis.io/launchmetrics/ai-preferences/launchmetrics-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Launchmetrics's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Marketing
- Public Relations
- Media Monitoring
- Social Media
- Analytics
- Fashion
- Luxury
- Beauty
- Brand Performance
- Event Management
- Search
---
