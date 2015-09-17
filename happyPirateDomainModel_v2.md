![Happy Pirate Domain Model v2](http://yuml.me/68049cfd.png)

Most of our critique was about too few associations/multiplicity. We feel that adding too many associations will just be unnecessary noise explaining obvious things. We did although add _views_ between _Member_ and _Event_ to show that a member is restricted to viewing events, and not editing events. 

We changed the multiplicity between _Boat_ and _Berth_ from 1 to 0...1, since a boat is not assigned a berth during off-season.

We also got feedback saying that our _Place_ and _Image_ attributes should be classes, but we do not see how we would benefit from this, as they both are texts/descriptions in the end.

[Peer Review 1](https://www.dropbox.com/sh/k6cm1ech26yh8br/AADmuRVo1502neDwFMpURtEqa/Workshop_1/Sent%20Peer%20reviews/45.%20sk222sw%40student.lnu.se?dl=0) from Jonas Mattsson

[Peer Review 2](http://1dv406.rpkn.se/workshop/2015/09/15/Peer-review-Sonny-Mattias-Adam.html) from Robin Karlsson