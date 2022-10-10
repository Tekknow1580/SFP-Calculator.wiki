# Create A Production Plan

Parameter : `RecipeName`
- `Alt` Key Word In Front Of The `RecipeName` Will Use alt Recipes.
- `Gen` Key Word In Front Of The `RecipeName` Will Use Power Gen Recipes.

Parameter : `UnitPerMin`
- Default Value Is The Recipes Default Value.

``` CSharp
SFPPlanner SFPPlaner = new SFPPlanner();
var ProductionPlan = SFPPlaner.Produce(RecipeName, UnitPerMin);
```
