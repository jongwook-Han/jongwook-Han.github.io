---
layout: page
title: audience
permalink: /audience/
description: Open the login-protected Google Analytics dashboard.
sitemap: false
analytics: false
_styles: |
  .audience-shell {
    padding: 1.35rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 1.4rem;
    background: var(--global-card-bg-color);
    box-shadow: 0 20px 40px -28px var(--global-shadow-color);
  }

  .audience-note {
    margin-bottom: 0.9rem;
    color: var(--global-text-color-light);
  }

  .audience-steps {
    margin-bottom: 0;
    padding-left: 1.2rem;
  }

  .audience-steps li + li {
    margin-top: 0.55rem;
  }
---
{% if site.enable_google_analytics and site.google_analytics != blank %}
  <div class="audience-shell">
    <p class="audience-note">
      View countries, cities, traffic sources, and popular pages in Google Analytics.
      Sign in with the Google account that owns this site's Analytics property to view its statistics.
    </p>
    <a class="btn btn-primary" href="{{ site.google_analytics_dashboard_url | escape }}" target="_blank" rel="noopener noreferrer">
      Open Google Analytics
    </a>
  </div>
{% else %}
  <div class="audience-shell">
    <p class="audience-note">
      Google Analytics is ready to connect, but tracking is not active yet.
    </p>
    <ol class="audience-steps">
      <li>Sign in at <a href="https://analytics.google.com/" target="_blank" rel="noopener noreferrer">Google Analytics</a> and create a GA4 property.</li>
      <li>Add a Web data stream for <code>https://jongwook-han.github.io</code>.</li>
      <li>Copy the measurement ID starting with <code>G-</code> into <code>google_analytics</code> in <code>_config.yml</code> and keep <code>enable_google_analytics</code> enabled.</li>
      <li>Deploy the site, visit a public page, and check the Realtime report in Google Analytics.</li>
    </ol>
  </div>
{% endif %}
