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

# 2021-10-06: Brainstorm
First of all I've had a way better idea for species to focus on - edible things! Fits in line with the whole "reconnect" idea even better and allows for finding a diversity of different taxa. 

Let's brainstorm how this API should work.

Right off the bat we want an API that takes into account space and time. What then, is the best representation of space and time?

### Space
On the one hand you could do something simple like a lat-lon-radius triplet to get an "area". Thing is that this perspective on space basically never exists. You're either looking at a town, state, or a rectangular space on a phone, tablet, or computer. More reasonably then I think we want to search by polygon. That way you can ask a whole load of more meaningful questions such as "what edibles are in my state". This also would allow for some pretty cool searches because you could input particular parks or mountains, generate a map of 20 minute driving distances with a walking buffer and look that up too. Or ask things like what's along this river in its full extent? So *space will be represented by a polygon*.

Note that there might be times when we don't actually want to do a spatial search. Instead we may want to know which places are best for a particular taxa or point in time given an array of other query parameters. This just means we'll need to be able to return spatial information on particular species as well. 

### Time
Time I think is similar in that you could put in today's date but really you're interested in different representations of time. For example you might be interested in a particular season, or maybe a holiday weekend, or a particular month. This might also be the situation where you actually want to build out a timeline of a particular region. This just means time may not actually be present in the search. Overall though I think specifying a time range is what we're going for here. 

### Environment and Other Factors
This one gets a lot trickier. Indeed I think I'm going to have to go through some of my new field guides to understand what other features may be relevant here. But suffice it to say that having other search terms is going to be very relevant. I just don't know what those are going to be.

### Breaking Up the Tasks
There are, I think, two general tasks here. One is recommendations of taxa, the other is giving the data relevant to each taxa. Actually perhaps there are three tasks. (1) Filtering taxa based on inputs. (2) Retrieving data on the taxa. (3) Organizing the information by some sense of relevance or usefulness. Indeed really what we're building is a search engine. I think the first feature I want to build is the first of these general tasks. Then we can do the other two in subsequent steps (note we'll need to input data on each of the taxa to do (1) so (2) may just fall out of it). 

### Lineup
1. Browse through some of these field guides and get a sense of a few environment features to add into the search from the start
2. Determine exactly how the searches are going to work
3. Setup an elasticsearch cluster 
4. Index documents
5. Setup a restful API to sit in front of the cluster