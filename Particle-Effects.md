# ParticleComponent
```ParticleComponent``` is a subclass of ```RenderComponent``` which can be attached to entities to allow them to produce particles, as specified by a ```ParticleEffectsConfig```.

## Functions
A ParticleComponent has constructor ```ParticleComponent(ParticleEffectsConfig)``` which takes a ```ParticleEffectsConfig```.

The following additional functions are defined within ```ParticleComponent```:
- ```void startEffect(String effectName)```
- ```void stopEffect(String effectName)```
These start and stop the effect of name ```effectName``` within the config file. The effect will be centered on the entity.

# ParticleEffectsConfig

## 