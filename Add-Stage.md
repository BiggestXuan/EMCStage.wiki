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