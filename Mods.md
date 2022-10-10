# How To Create Your Own Mods

### Mod Folder (*.csv)

| ItemsDB | BuildingsDB | RecipesDB | AltRecipesDB  |PowerGenDB |
| ------- | ----------- | --------- | ------------- | --------- |
| Resources, Tools Any Item Used In A Recipe. | Buildable Used To Produce Items Via Recipes Or To Produce Power. | Recipes To Produce Items. | Alternate Recipes To Produce Items. Can Not Have An Alt Without A Default Recipe. | Recipe To Use A Item To Produce Power. |

    * You Must Have At Lest One Of The Files In Your Mod Folder For Obvious Reasons.
    * If You Want To Use Custom Items And Buildings In Your Recipes Then You Must Have A ItemsDB And Or BuildingDB File In Your Mod Folder

### Finalize
After You Finished Your Mod Folder Compress (Zip) Our Folder Into A *.Zip File.
<br/>
    * The File Name Is Your Mod Name.

## Items :
* ID Field Must Have The Mod Tag (M_).
### File Name
ItemsDB.csv
### File Structure
|     | ID  | Name | Category |
| --- | --- | ---- | -------- |
| **Structure** | M_  | ItemName | Category |
| **Example 1** | M1  | FICSMAS Gift | FICSMAS |
| **Example 2** | M20 | Box | Other |

### Structure Example
```
ID,Name,Category
M1,FICSMAS Gift,FICSMAS
M2,Candy Cane,FICSMAS
M3,Actual Snow,FICSMAS
```

### Valid Categories
```
Ores,
Ingots,
Material,
Liquids,
Gas,
StdParts,
IndParts,
AdvParts,
Nuclear,
Consumed,
Container,
Special,
FICSMAS,
Other
```

## Buildings :
* ID Field Must Have The Mod Tag (M_).
### File Name
BuildingsDB.csv
### File Structure
|     | ID  | Name | Category | PowerUsed |
| --- | --- | ---- | -------- | --------- |
| **Structure** | M_  | BildingName | Category | Max MW |
| **Example 1** | M1  | Smelter | Production | 4 |
| **Example 2** | M1  | Coal Generator | Generators | 75 |
| **Example 3** | M20 | Master Maker | Other | 100 |

### Structure Example
```
ID,Name,Category,PowerUsed
M1,Master Maker,Other,100
M2,Supper Furnace,Production,80
M3,Hidro Plant,Generator,100
```

### Valid Categories
```
Extraction,
Production,
Generators,
Special,
Other
```

## Recipes :
* ID Field Must Have The Mod Tag (M_).
* If You Want To Use Custom Items And Buildings In Your Recipes Then You Must Have A ItemsDB And Or BuildingDB File In Your Mod Folder.
* Recipes Can Get Confusing Very Fast.
* The First Output Is Reserved  For The Primary Item For.
* Its Recommended To Only Have One Recipe For The Primary Item.
Any Other Recipes To Produce The Primary Item Must Be Under Alt Recipes.
* No Spaces For Input And Output Columns.
* To Use Build In Items And Buildings ID's, Don't Add The Mod Tag (M_).
### File Name
ResipesDB.csv
### File Structure
|     | ID  | Name | Factory | Input | Output |
| --- | --- | ---- | ------- | ----- | ------ |
| **Structure** | M_ | RecipeName | Building ID | Input ID <code>&#124;</code> Per Min | Output ID <code>&#124;</code> Per Min|
| **Example 1** | M1  | FICSMAS Gift | 0 |  | M1<code>&#124;</code>1|
| **Example 2** | M8 | Candy Cane | 7 | M1<code>&#124;</code>15 |M2<code>&#124;</code>5 |
| **Example 3** | M8 | Sweet Fireworks | 8 | M10<code>&#124;</code>15 ; M2<code>&#124;</code>7.5 |M14<code>&#124;</code>2.5 |
| **Example 4** | M1 | Supper Ingot | M1 | 14<code>&#124;</code>10 ; 15<code>&#124;</code>10 ; M1<code>&#124;</code>10 | M2<code>&#124;</code>10 ; 11 <code>&#124;</code>1|

### Structure Example
```
ID,Name,Factory,Input,Output
M1,FICSMAS Gift,0,,M1|1
M8,Candy Cane,7,M1|15,M2|5
M11,Sweet Fireworks,8,M10|15;M2|7.5,M14|2.5
M1,Supper Ingot,M1,14|15;15|7.5;M1|10,M2|10;11|1
```

## Alt Recipes :
* ID Field Must Have The Mod Tag (M_).
* Can Not Have Alt Recipes Without A Default Recipe.
* If You Want To Use Custom Items And Buildings In Your Recipes Then You Must Have A ItemsDB And Or BuildingDB File In Your Mod Folder
* Recipes Can Get Confusing Very Fast.
* The First Output Is Reserved  For The Primary Item For.
* No Spaces For Input And Output Columns.
* To Use Build In Items And Buildings ID's, Don't Add The Mod Tag (M_).
### File Name
AltResipesDB.csv
### File Structure
|     | ID  | Name | Factory | Input | Output |
| --- | --- | ---- | ------- | ----- | ------ |
| **Structure** | M_ | RecipeName | Building ID | Input ID <code>&#124;</code> Per Min | Output ID <code>&#124;</code> Per Min|
| **Example 1** | M1  | FICSMAS Gift | 0 |  | M1<code>&#124;</code>1|
| **Example 2** | M8 | Candy Cane | 7 | M1<code>&#124;</code>15 |M2<code>&#124;</code>5 |
| **Example 3** | M8 | Sweet Fireworks | 8 | M10<code>&#124;</code>15 ; M2<code>&#124;</code>7.5 |M14<code>&#124;</code>2.5 |
| **Example 4** | M1 | Supper Ingot | M1 | 14<code>&#124;</code>10 ; 15<code>&#124;</code>10 ; M1<code>&#124;</code>10 | M2<code>&#124;</code>10 ; 11 <code>&#124;</code>1|

### Structure Example
```
ID,Name,Factory,Input,Output
M1,FICSMAS Gift,0,,M1|1
M8,Candy Cane,7,M1|15,M2|5
M11,Sweet Fireworks,8,M10|15;M2|7.5,M14|2.5
M1,Supper Ingot,M1,14|15;15|7.5;M1|10,M2|10;11|1
```

## Power Gen Recipes :
* ID Field Must Have The Mod Tag (M_).
* Recipes Can Get Confusing Very Fast.
* There Is No Need To Add A Primary Output Item.
* The Power Output Is The Save As The `PowerUsed` In The `BuildingsDB`
* No Spaces For Input And Output Columns.
* To Use Build In Items And Buildings ID's, Don't Add The Mod Tag (M_).
### File Name
PowerGenDB.csv
### File Structure
|     | ID  | Name | Factory | Input | Output |
| --- | --- | ---- | ------- | ----- | ------ |
| **Structure** | M_ | RecipeName | Building ID | Input ID <code>&#124;</code> Per Min | Output ID <code>&#124;</code> Per Min|
| **Example 1** | M1 | Coal | 15 | 5<code>&#124;</code>15 |  |
| **Example 2** | M2 | Uranium | 18 | 78<code>&#124;</code>0.2 | 83<code>&#124;</code>10 |
| **Example 3** | M3 | Hydro Plant | M1 | 34<code>&#124;</code>100 |  |
| **Example 4** | M3 | RTG | M3 | M1<code>&#124;</code>1 |  |

### Structure Example
```
ID,Name,Factory,Input,Output
M1,Coal,15,5|15,
M2,Uranium,18,78|0.2,83|10
M3,Hydro Plant,M1,34|100,
M3,RTG,M3,M1|1,
```