Traits:
* AList with cases ANil, ACons and AMany
* AOption with cases ANone, ASome and AMaybe
* ABool with cases ATrue, AFalse and AUnknown

***
Method signatures:

* aHead (l: Set[AList]): Set[AOption[AInt]]
* aTail (l: Set[AList]): Set[AOption[AList]]
* isNil (l: Set[AList]): Set[ABool]