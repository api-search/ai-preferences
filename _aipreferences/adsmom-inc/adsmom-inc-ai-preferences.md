---
api_specs:
- filename: adsmom-inc-account-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Account API
  slug: adsmom-inc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-account-api-openapi.yml
- filename: adsmom-inc-analytics-google-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · Google API
  slug: adsmom-inc-analytics-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-google-api-openapi.yml
- filename: adsmom-inc-analytics-meta-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · Meta API
  slug: adsmom-inc-analytics-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-meta-api-openapi.yml
- filename: adsmom-inc-analytics-tiktok-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · TikTok API
  slug: adsmom-inc-analytics-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-tiktok-api-openapi.yml
- filename: adsmom-inc-explore-google-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · Google Ads API
  slug: adsmom-inc-explore-google-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-google-ads-api-openapi.yml
- filename: adsmom-inc-explore-linkedin-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · LinkedIn Ads API
  slug: adsmom-inc-explore-linkedin-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-linkedin-ads-api-openapi.yml
- filename: adsmom-inc-explore-meta-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · Meta Ads API
  slug: adsmom-inc-explore-meta-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-meta-ads-api-openapi.yml
- filename: adsmom-inc-explore-tiktok-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · TikTok Ads API
  slug: adsmom-inc-explore-tiktok-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-tiktok-ads-api-openapi.yml
- filename: adsmom-inc-insights-google-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Google API
  slug: adsmom-inc-insights-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-google-api-openapi.yml
- filename: adsmom-inc-insights-instagram-organic-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Instagram Organic API
  slug: adsmom-inc-insights-instagram-organic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-instagram-organic-api-openapi.yml
- filename: adsmom-inc-insights-linkedin-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · LinkedIn API
  slug: adsmom-inc-insights-linkedin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-linkedin-api-openapi.yml
- filename: adsmom-inc-insights-meta-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Meta API
  slug: adsmom-inc-insights-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-meta-api-openapi.yml
- filename: adsmom-inc-insights-tiktok-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · TikTok API
  slug: adsmom-inc-insights-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-tiktok-api-openapi.yml
- filename: adsmom-inc-insights-tiktok-organic-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · TikTok Organic API
  slug: adsmom-inc-insights-tiktok-organic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-tiktok-organic-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, harvest, or bulk-download any Content or data from the Service without our prior written consent;
  agent_onboarding:
    stance: unstated
    text: null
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
    llms_txt_url: https://adsmom.com/llms.txt
    x-probed: https://adsmom.com
  train_ai:
    stance: conditional
    text: Use the Service, Content, or User Data to create, train, or improve a competing product or service;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Adsmom
provenance_date: '2026-11-09'
provider_name: Adsmom
provider_slug: adsmom-inc
slug: adsmom-inc-ai-preferences
source_date: '2026-11-09'
source_filename: adsmom-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adsmom.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adsmom\naid: adsmom-inc\nurl: https://adsmom.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service, Content, or User Data to create, train, or improve a competing product or service;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, harvest, or bulk-download any Content or data from the Service without our prior written\n    consent;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://adsmom.com/llms.txt\n  x-probed: https://adsmom.com\n"
source_yaml_url: https://artifacts.apis.io/adsmom-inc/ai-preferences/adsmom-inc-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Adsmom's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Artificial Intelligence
- MCP
- Software-as-a-Service
- OpenAPI
- REST
- Analytics
- Social Media
- Agent-Native
---
