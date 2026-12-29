---
title: Projects
layout: page
---

<ul class="project-list">
<% projects.each do |project| %>
<%= project_list_item(project) %>
<% end %>
</ul>
