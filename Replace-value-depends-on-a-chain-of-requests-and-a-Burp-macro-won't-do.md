If your desired replace value depends on a chain of requests (just like a macro) but Burp cannot see those parameters (e.g., JSON, serialization, really anything that's not formatted as 'name=value'), then configuring a Burp macro will not be sufficient.

In addition to configuring the macro, you must create one CPH tab per macro request and set each one up to find, insert/replace and cache each request appropriately.

Generally:  
* The first request will not need to be modified, but will need to cache (use CPH's scope). Note that disabled tabs still cache messages in scope.
* The second through penultimate requests will need to cache as well as find/replace your desired values so as to preserve the integrity of all values in the chain.
* The final request must be configured to act on the final macro response to finally modify the original request.

This generic chain of events happens as follows:
* I must modify request _my_req_
* The value I need to insert/replace in _my_req_ depends on a series of requests with non-HTTP parameters

When everything is configured as above and _my_req_ comes through Burp:

1. _my_req_ triggers the rule I've configured
1. the rule, in turn, triggers the macro
1. the first macro request is issued
1. CPH's first tab caches the first macro request/response
1. CPH's remaining tabs do nothing (they're all out of scope at this point)
1. the second macro request is issued
1. CPH's first tab does nothing (out of scope)
1. CPH's second tab is now in scope and uses the cached response from the first tab to modify this second macro request
1. rinse and repeat for all remaining tabs except the last tab
1. CPH's last tab acts on the macro's final response, having a good value from the unbroken chain of properly modified requests within the configured macro