# The Problem
I quickly ran into an issue where there are generally not well defined "ranges" for species. It'll be things like central U.S. or "in these counties" which doesn't really translate into a useful polygon automatically. 

# The Solution
So what I want to do is capture the species instances in grid cells so that I can represent at any level of granularity the "range" of a species as it's known today. Basically you ask for a taxa and you get back grid cells at various levels which allows you to recreate the polygons. Pretty sure H3 can do this, so I'm gonna learn about that!