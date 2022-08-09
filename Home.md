Welcome to the congressional-data-scraper wiki!

With the time outs  it takes about 5 hours to get 10,000 records

so it will take 50 hours to get 100,000 records 

about 15 hours to get 6 months 

The "congress.gov" website mandates retry times after an amount of API hits. Because their website does not specify or request the lengths for retry times, we provide two solutions: a) we catch the retry time for when CDS has exhausted Record hits (about 8 minutes) and b) we impose our own retry time (10 minutes) for when a rety time is not returned by the site (e.g. when the site mandates a retry time before going to the next results page). 