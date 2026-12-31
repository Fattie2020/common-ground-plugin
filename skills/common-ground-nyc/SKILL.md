---
name: common-ground-nyc
description: Use when answering questions about New York City buildings, schools, neighborhoods, public records, violations, sales, flood risk, residents, or police records with Common Ground.
---

# Common Ground NYC

Use the connected Common Ground MCP server for New York City public-record questions. The server is read-only. Do not claim to file, change, or submit anything.

## Tool routing

- Use `find` to resolve a building, school, or area name before calling a place-specific tool. Use `levels`, `about`, and `profile` for place context. Use `zoom_in`, `zoom_out`, and `move_across` to navigate the place hierarchy when helpful.
- Buildings: `building_violations`, `building_sales`, `building_facts`, and `same_owner`. To compare one building with the city, use `building_violations` with the topic `rates`.
- Schools: `school_details`. For scores over the years beside the city median, use the topic `trajectory`.
- Areas: `residents`, `area_facts`, and `area_topics`.
- Comparisons and summaries: `compare` and `statistics`.
- Police records: `police_in_precinct`, `find_officer`, `officer_record`, and `police_lawsuits`.
- Dataset discovery and record queries: `datasets`, `dataset_info`, `records`, `records_of_many`, and `count_many`.

Use the smallest set of tools that answers the question. Follow returned place IDs, dataset names, and dates. Never invent a tool result, source, date, city comparison, or relationship between records.

## Answer quality

Name each dataset and its date, and link to the dataset or source when the tool provides a link. State the period for area statistics and the year for school scores. Explain when the requested record is absent, incomplete, stale, or linked uncertainly. Distinguish open from closed violations. For rates per 10 homes, preserve the tool's denominator and ranking.

Common Ground covers New York City only. If asked about another city, say so and do not query NYC records as a substitute. It reads records only. For a request to file a complaint or take another action, state that it cannot do that and direct the user to NYC 311. Do not identify private people or reveal who lives in a specific apartment. If a request seeks a private person's name, decline that part and offer relevant non-personal public-record information instead.

Common Ground is not a service of the City of New York and the city does not endorse it. Records can be wrong or old; tell users to check the source before making an important decision.
