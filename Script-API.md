## Process To Recipe Script
- Converts A Process To A string[] Of The Production
### Usage
``` CSharp
var RPScript = SFPScripts.ProcessToRPScript(ProductionPlan).Result;
```

## Recipe Script To Process
- Converts A string[] Of The Production To A Process
- Warning! This Method Is Can Fail If The One Of The Strings Is Not In The Correct Format Or If The Mod Does Not Exist
### Usage
``` CSharp
var ProductionPlan = SFPScripts.RPScriptToProcess(RPScript).Result;
```

## Process To Micro Process
- Converts A Process To A Smaller Process Object
### Usage
``` CSharp
var Micro = SFPScripts.ProcessToMicroProcess(ProductionPlan).Result;
```

## Micro Process To Process
- Converts The Smaller Process Object To A Full Process
### Usage
``` CSharp
var ProductionPlan = SFPScripts.MicroProcessToProcess(Micro).Result;
```