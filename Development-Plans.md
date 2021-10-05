# 2021-10-05: Initial Features/Focus
There's obviously a lot of different features one could build into a reverse field guide and there's a lot of ground (and taxa) to cover. So in the spirit of minimum lovable products (MLPs) it seems prudent to choose a bite sized focus to start with. 

For starters, which kinds of taxa do we want to cover? For me (and let's be honest, this whole thing is to scratch a personal itch), I've always wondered about plants. They're everywhere around me and yet the times for flowers and fruit (which is also the only time it's possible to identify most of them) are so sporadic that I miss most of them. Yet plants themselves are a pretty huge category themselves. So in the spirit of the [Complete Arbortrary Podcast](https://arbortrarypod.com/) which I absolutely love, let's create a reverse field guide for trees!

Now the main things I want to get from a reverse field guide are:
1. When should I look for them (in bloom, having fruit, etc)
2. Where should I look for them (iNaturalist data, ranges, etc)
3. What should I be looking for? (environment, etc)
4. How do I actually do the ID?
5. Track what I've seen and recommend what I haven't (organize my search from easy to hard?)
6. Being able to search for species and how to find them
7. Let me contribute back to iNaturalist!

To pull this out into features:
* A database of information per taxa from which I can build recommendations, ID guides, etc
* An ID'ing guide for each species
* A recommendation engine for time, space, and my prior findings
* A search engine to comb through the data myself
* A recommendations page
* Integration back to iNaturalist (perhaps for tracking myself as well)
* Tracking of my progress

That's obviously a lot of stuff. So what's the simplest I can go that'd still be useful and cool? Given it's almost winter and the ideal time for ID'ing trees is probably a ways off, I think location/environment based recommendations would actually be the best. We can divide that out into a recommendation service and the UI itself and obviously the UI is only useful once the recommendation service is there, so we can start with the recommendations! So, if I plug in:
* Location
* Environment (marsh, forest, hill, etc)
It'd be amazing if I got back what to look for, hints, and an IDing guide. 

Then a followup would be to integrate with iNaturalist to get more fidelity on what others have found in the area. But this gives me a great place to start!
