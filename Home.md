Welcome to the sa-power-pipeline wiki!

This wiki is for the developer but it can be valuable to the reader (who is not the developer/ creator).

The API doesn't let you ask "What's the load shedding schedule for Fourways" directly. It makes you go through three separate lookups:
1. Status (Iteration 2) -> Tells you the national stage only (e.g. "Stage 2"), nothing suburb specific.
2. Area Information (Iteration 5) -> given an area ID, tells you which schedule(s) exist for that area - but not the actual times.
3. Schedule Information (Iteration 6, this one) -> given one of those schedule IDs, gives you the actual dates/ times power will go off.

So Iteration 6 needs an ID that only exists inside the file Iteration 5 already created. It's not something I can hand you - it's specific to Fourways and only appears in your own output.

