# Worldgen

How Nature Arise overhaul worldgen: 
* 11 new [Biomes](TODO) 
* Many new [worldgen features](TODO) (primarly used by NA biomes but some generates in vanilla biomes or globally)

NA has [config](config), so you can configure mod how you want (region weight, per biome toggle).

> ##  Biome generation
> NA uses [TerraBlender](https://github.com/Glitchfiend/TerraBlender) for in world biome generation. Using TB allows for biome generation that is comapatible with (most of) other mods, thanks to regions.  
> ### What is region?
> NA has multiple regions (Vanilla biome worldgen acts as region). Each one of them has its own biomes. For each biome is defined where it should generate base on climate patameters or just what Vanilla biomes it should replace. But each region has its own weight meaning there is cahnce if it will be chosen (if biomeX should be replced by biomeY it will only happend in Z% of chances due to region weight, thanks to that you can find both biomes in world).
> 
> You can change weight of NA regions in [config](TODO). See info about regions:
> * [CommonRegion](CommonRegion)
> * [RareRegion](RareRegion)
> * [MapleMarshRegion](MapleMarshRegion)
> * [FirRegion](FirRegion)