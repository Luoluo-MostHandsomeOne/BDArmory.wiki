# About Armor Config
Here are all the variables of a armor config, but you can ignore some of them.
```
BDARMOR
{
    ArmorRootTransform = (a string)
    ExplodeMode = (an enum)
    EquivalentThickness = (a float)
    blastRadius = (a float)
    blastPower = (a float)
    blastHeat = (a float)
    explModelPath = (a string)
    explSoundPath = (a string)
}
```
## ArmorRootTransform
This variable is the name of the transform that attach the colliders(include children), and the default value is the transform of the part.
## ExplodeMode 
This variable decide the part's behavior after penetration.
### Always
The part will always explode after be penetrated with the fixed parameter.
### Dynamic
The part may explode after be penetrated, and the damage is depending on the resources of the part.
### Never
This means that the part will never explode after penetration.
## blastRadius, blastPower, blastHeat, explModelPath, explSoundPath
These variables can be ignored if you want to use the default values.
see other config if you want to change them