## Log: 2022-01-16
Alright so here's my first personal ask: 
1. Given a series of filters, can I get a map that shows me the level of biodiversity across a region?
2. Given a specific region I've chosen and those same filters can I get the set of taxa I can expect to find there?

So if I'm trying to identify where a particular taxa might exist, what I'm really doing is looking at clues in a particular area. For example, what kind of habitat is there? Is it within the overall range? What time of year is it? These filtering criteria effectively give me an overall score for the likelihood that a particular taxa will be found in a particular location. 

What I'd like to start with is a particular group of taxa (like trees) and then work out what kinds of filtering layers I'd want to have. 

Alright according to **Trees of North America** by the National Audubon Society the first two major defining factors of tree ranges is temperature and rainfall which effectively define their _climate envelopes_.

I want to index all of the spatial data using H3 grid cells - https://h3geo.org/

I think I found the temperature and precipitation data I want to use: https://developers.google.com/earth-engine/datasets/catalog/IDAHO_EPSCOR_GRIDMET
