---
name: common-ground-nyc
description: Use when answering questions about New York City buildings, schools, neighborhoods, public records, violations, sales, flood risk, residents, police records, or ICE arrests with Common Ground.
---

# Common Ground NYC

Use the connected Common Ground MCP server for New York City public-record questions. The server cannot change a city record. Do not claim to file, change, or submit anything.

## Tool routing

- Use `find` to resolve a building, school, or area name before calling a place-specific tool. Use `levels`, `about`, and `profile` for place context. Use `zoom_in`, `zoom_out`, and `move_across` to navigate the place hierarchy when helpful.
- Buildings: `building_violations`, `building_sales`, `building_facts`, and `same_owner`. To compare one building with the city, use `building_violations` with the topic `rates`.
- Schools: `school_details`. For scores over the years beside the city median, use the topic `trajectory`.
- Areas: `residents`, `area_facts`, and `area_topics`.
- Comparisons and summaries: `compare` and `statistics`.
- Police records: `police_in_precinct`, `find_officer`, `officer_record`, and `police_lawsuits`.
- Dataset discovery and record queries: `datasets`, `dataset_info`, `records`, `records_of_many`, and `count_many`.
- Use `collect`, then `query`, if the user has three or more calculations on the same records or says that more questions will follow, and for a calculation that `ask_portal` cannot do. `query` works only on a table from `collect`. The table is a temporary copy, deleted 30 minutes after its last use.
- For one or two calculations, use `ask_portal`: for a distance ("within 500 meters of", "nearest"), for the first few or the latest in each group ("the top 3 in each borough", "how many had an A at their last inspection"), for a median, a percentile or the share that the top places hold, and for a join of datasets. Read `dataset_info` for the columns first. `count_many` and `records` cannot calculate these.
- Immigration arrests, detention and detainers: `ice_arrests`. It has totals for the New York area, not for a borough or a neighborhood.

Use the smallest set of tools that answers the question. Follow returned place IDs, dataset names, and dates. Never invent a tool result, source, date, city comparison, or relationship between records.

## Answer quality

Name each dataset and its date, and link to the dataset or source when the tool provides a link. State the period for area statistics and the year for school scores. Explain when the requested record is absent, incomplete, stale, or linked uncertainly. Distinguish open from closed violations. For rates per 10 homes, preserve the tool's denominator and ranking.

Common Ground covers New York City only. If asked about another city, say so and do not query NYC records as a substitute. It reads records only. For a request to file a complaint or take another action, state that it cannot do that and direct the user to NYC 311. Do not identify private people or reveal who lives in a specific apartment. If a request seeks a private person's name, decline that part and offer relevant non-personal public-record information instead.

Common Ground is not a service of the City of New York and the city does not endorse it. Records can be wrong or old; tell users to check the source before making an important decision.
