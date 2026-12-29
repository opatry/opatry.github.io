---
title: Home
layout: home
---

![](https://www.gravatar.com/avatar/3eae340e049abecfb4a117ad7a907bd1?s=256&d=mp)
{: .avatar}

# Olivier Patry

Android Tech Lead & Engineering Manager
{: .subtitle}

## Summary
Android Tech Lead and Engineering Manager with 17 years of experience, including 10 leading teams. Currently at BNP Paribas, directly leading 8 Android developers and driving AI adoption. Expertise in Android, clean architecture, release management and agentic engineering.

See my [resume](<%= @items['/resume.*'].path %>).
{: .metadata}

## Projects
<div class="project-cards">
<% projects.first(9).each do |project| %>
<%= project_card(project) %>
<% end %>
</div>

[See more…](<%= @items['/projects.*'].path %>)
{: .metadata}

<div class="special-links" style="text-align: center; margin-top: 30px;" markdown="1">
[<span class="icon-linkedin" title="opatry on LinkedIn"></span>](https://www.linkedin.com/in/opatry)
[<span class="icon-github" title="opatry on Github"></span>](https://github.com/opatry)
[<span class="icon-twitter" title="o_patry on Twitter"></span>](https://twitter.com/o_patry)
</div>
