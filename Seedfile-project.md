Generation order / ownership relationships

1. User creates campaigns
1. Campaign has users assigned to them
1. User has players
1. Players have countries
1. Countries have neighbors
1. Countries have states

Independent look ups ...

* Campaigns have players
* Campaigns have countries

---

Seedfile primary has a bunch of if statements to control the order...codesmell?  Refactor into more functions to pass results, but this still technically leaves the if statements (although cleaner reading)?

Last work ... need to remove the malformed player thing from db countries table!!!