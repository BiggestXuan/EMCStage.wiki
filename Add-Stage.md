# 1.1.0
## DataPack:  
  
```
{
  "type": "emc_stage:stage_limit",
  "limit_item": {
    "item":"minecraft:iron_ingot"
  },
  "stages": ["two","three"],
  "require": true
}
```
  
## CraftTweaker  
  
```
<recipetype:emc_stage:stage_limit>.add(IItemStack stack,String[] stages,boolean required)
```
  
If the "required" here is true, all the stages need to be reached; if it is false, only one of the stages needs to be reached.  
  
# 1.0.0
## DataPack:  
  
```
{
  "type": "emc_stage:stage_limit",
  "limit_item": {
    "item":"minecraft:bedrock"
  },
  "stage": "two"
}
```
  
## CraftTweaker:
  
```
<recipetype:emc_stage:stage_limit>.add(IItemStack item,string stage);
```
  
PlayerEntity Expansion:  
  
|Method|Return Value|
|--|--|
|getEMC()|long|
|getBigIntegerPlayerEMC|java.math.BigInteger|
|setEMC(long value)|void|
|hasKnowledge(IItemStack stack)|boolean|
|addKnowledge(IItemStack stack)|boolean|
|removeKnowledge(IItemStack stack)|boolean|