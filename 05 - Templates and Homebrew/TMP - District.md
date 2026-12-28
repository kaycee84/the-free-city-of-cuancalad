<%*
let district = tp.file.title;
if (/^Untitled(?: \d+)?$/i.test(district)) {
  const name = await tp.system.prompt("District name");
  if (name && name.trim()) {
    district = name.trim();
    await tp.file.rename(district);
  }
}
%>---
title: <% JSON.stringify(district) %>
audience: GM
tags:
  - district
  - active
---

## Table of Contents

- [[#District Description]]
	- [[#Architecture]]
	- [[#District Life]]
- [[#Points of Interest]]
- [[#Current Vibes]]
	- [[#Pressure]]
- [[#Notable NPCs]]
- [[#Influential Factions]]

## District Description

> [!tip] Summary
> Describe the district's identity, location, principal industries, economic standing, and importance to Cuancalad.
>
> Describe its neighborhood institutions, reputation, and defining social characteristics.

### Architecture

*Describe the historical architectural influences, building materials, housing, street layout, commercial and public buildings, and surviving historical features. Link reference images or established landmarks where appropriate.*

### District Life

*Describe the population by ancestry, historic families, migration, cultural communities, religious customs, occupations, sporting traditions, and everyday social life. Include demographic figures where established.*

## Points of Interest

- Neighborhood name
  - Point of interest (replace with a wiki-link to the relevant note or heading)
- Neighborhood name
  - Point of interest
- Neighborhood name
  - Point of interest
- Neighborhood name
  - Point of interest

## Current Vibes

*Describe the district's present mood, street activity, daily routines, local gossip, sporting news, and the concerns occupying residents.*

### Pressure

*Describe developing conflicts, the NPCs and factions involved, their competing objectives, public opinion, and the consequences if tensions escalate. Distinguish rumors from established events.*

## Notable NPCs

| Name | Role | Roleplaying Notes |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

## Influential Factions

| Faction | Local Influence | Current Agenda |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |
