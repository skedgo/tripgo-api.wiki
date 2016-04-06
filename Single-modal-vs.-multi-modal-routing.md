> How do I get these sweet results which combine taxis or other private transport modes with public transport?

You need to specify multiple modes in the `routing.json` requests, e.g., by using `modes=pt_pub&modes=ps_tax`. You can specify a long list of modes as the API will then return suitable combinations for any of those.


> What if I want to get both public-transport-only results and mixed results?

In this case you need to currently send off two requests: Say, one with `modes=pt_pub` and one with `modes=pt_pub&modes=ps_tax`.

We've done it this way as the mixed-modal can be a fair bit slower as the routing engine has more combinations too crunch and, typically, also depends on more external API calls, which slows things down further.

Requests that specify more than one mode will only return results which use at least two of the specified modes. That way you don't need to do duplicate detection between the single-modal and mixed-modal results.

