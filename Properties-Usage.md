
<br><br/>

# Описание
На этой странице описано, какие `X-Ray`-свойства используют разные форматы. Значения этих свойств читаются/записываются во время импорта/экспорта. Список параметров может зависеть от версии формата. В некоторых версиях используемые свойства могут отличаться. Ниже перечислены списки свойств для всех версий форматов.

<br><br/>

## *.object
Параметры объекта из панели [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object)  блок `Object`:  
- [Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#type)
    - Static
    - Dynamic
    - Progressive
    - LOD
    - HOM
    - Multiple Usage
    - Sound Occluder
- [HQ Export](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#hq-export)
- [LOD Reference](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#lod-reference)
- [User Data](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#user-data)
- [Анимации из списка Motions](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#motions)
- [Ссылки на анимации из списка Motion Refs](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#motion-refs)
- [Revision > Owner Name](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#owner-name)
- [Revision > Create Time](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#created-time)
- [Revision > Moder Name](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#moder-name)
- [Revision > Modified Time](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#modified-time)

Параметры меша из панели [X-Ray Engine: Mesh](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Mesh):  
- [Visible](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Mesh#visible)
- [Locked](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Mesh#locked)
- [Smoothing Groups Mask](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Mesh#smoothing-groups-mask) (Используется только во время импорта. Во время экспорта не используется)

Параметры материала из панели [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material): 
- [Shader](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#shader)
- [Compile](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#compile)
- [Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#material)
- [Two Sided](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#two-sided)

Параметры костей из панели [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone): 
- [Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#material)
- [Length](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#length)
- [Shape Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-type)
- [Shape ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-id) (если `Shape Type` установлен на `Custom`)
- [No Pickable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-pickable)
- [No Physics](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-physics)
- [Remove After Break](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#remove-after-break)
- [No Fog Collider](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-fog-collider)
- [Joint Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-type)
- [Joint ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-id) (если `Joint Type` установлен на `Custom`)
- [Breakable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#breakable)
- [Force](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#force)
- [Torque](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#torque)
- [Friction](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#friction)
- [Spring](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#spring)
- [Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#damping)
- [Limit X/Y/Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-minmax)
- [Limit X/Y/Z: Spring/Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-springdamping)
- [Steer: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#steer-minmax)
- [Slide Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#slide-z-minmax)
- [Rotate Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#rotate-z-minmax)
- [Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#mass)
- [Center of Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#center-of-mass)

Параметры анимаций из панели [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action): 
- [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#fps)
- [Speed](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#speed)
- [Accrue](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Falloff](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Type FX](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#type-fx)
- [Start Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#start-bone)
- [Power](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#power)
- [Bone Part](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#bone-part)
- [Stop](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#stop)
- [No Mix](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#no-mix)
- [Sync](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#sync)
- [Foot Steps](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#foot-steps)
- [Move XForm](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#move-xform)
- [Idle](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#idle)
- [Weapon Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#weapon-bone)

<br><br/>

## *.skl / *.skls
Параметры анимаций из панели [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action): 
- [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#fps)
- [Speed](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#speed)
- [Accrue](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Falloff](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Type FX](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#type-fx)
- [Start Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#start-bone)
- [Power](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#power)
- [Bone Part](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#bone-part)
- [Stop](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#stop)
- [No Mix](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#no-mix)
- [Sync](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#sync)
- [Foot Steps](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#foot-steps)
- [Move XForm](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#move-xform)
- [Idle](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#idle)
- [Weapon Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#weapon-bone)

<br><br/>

## *.ogf
Параметры объекта из панели [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object) блок `Object`:  
- [LOD Reference](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#lod-reference)
- [User Data](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#user-data)
- [Анимации из списка Motions](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#motions)
- [Ссылки на анимации из списка Motion Refs](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#motion-refs)
- [Revision > Owner Name](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#owner-name)
- [Revision > Create Time](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#created-time)
- [Revision > Moder Name](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#moder-name)
- [Revision > Modified Time](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#modified-time)

Параметры материала из панели [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material): 
- [Shader](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#shader)

Параметры костей из панели [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone): 
- [Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#material)
- [Shape Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-type)
- [Shape ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-id) (если `Shape Type` установлен на `Custom`)
- [No Pickable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-pickable)
- [No Physics](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-physics)
- [Remove After Break](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#remove-after-break)
- [No Fog Collider](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-fog-collider)
- [Joint Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-type)
- [Joint ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-id) (если `Joint Type` установлен на `Custom`)
- [Breakable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#breakable)
- [Force](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#force)
- [Torque](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#torque)
- [Friction](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#friction)
- [Spring](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#spring)
- [Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#damping)
- [Limit X/Y/Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-minmax)
- [Limit X/Y/Z: Spring/Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-springdamping)
- [Steer: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#steer-minmax)
- [Slide Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#slide-z-minmax)
- [Rotate Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#rotate-z-minmax)
- [Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#mass)
- [Center of Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#center-of-mass)

Параметры анимаций из панели [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action): 
- [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#fps)
- [Speed](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#speed)
- [Accrue](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Falloff](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Type FX](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#type-fx)
- [Start Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#start-bone)
- [Power](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#power)
- [Bone Part](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#bone-part)
- [Stop](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#stop)
- [No Mix](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#no-mix)
- [Sync](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#sync)
- [Foot Steps](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#foot-steps)
- [Move XForm](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#move-xform)
- [Idle](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#idle)
- [Weapon Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#weapon-bone)

<br><br/>

## *.omf
Параметры анимаций из панели [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action): 
- [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#fps)
- [Speed](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#speed)
- [Accrue](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Falloff](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#falloff)
- [Type FX](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#type-fx)
- [Start Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#start-bone)
- [Power](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#power)
- [Bone Part](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#bone-part)
- [Stop](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#stop)
- [No Mix](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#no-mix)
- [Sync](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#sync)
- [Foot Steps](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#foot-steps)
- [Move XForm](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#move-xform)
- [Idle](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#idle)
- [Weapon Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#weapon-bone)

<br><br/>

## *.anm
Параметры анимаций из панели [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action): 
- [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action#fps)

<br><br/>

## *.bones
Параметры костей из панели [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone): 
- [Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#material)
- [Shape Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-type)
- [Shape ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#shape-id) (если `Shape Type` установлен на `Custom`)
- [No Pickable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-pickable)
- [No Physics](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-physics)
- [Remove After Break](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#remove-after-break)
- [No Fog Collider](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#no-fog-collider)
- [Joint Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-type)
- [Joint ID](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#joint-id) (если `Joint Type` установлен на `Custom`)
- [Breakable](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#breakable)
- [Force](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#force)
- [Torque](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#torque)
- [Friction](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#friction)
- [Spring](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#spring)
- [Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#damping)
- [Limit X/Y/Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-minmax)
- [Limit X/Y/Z: Spring/Damping](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#limit-xyz-springdamping)
- [Steer: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#steer-minmax)
- [Slide Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#slide-z-minmax)
- [Rotate Z: Min/Max](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#rotate-z-minmax)
- [Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#mass)
- [Center of Mass](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#center-of-mass)

<br><br/>

## *.dm
Параметры объекта из панели [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object)  блок `Details`:  
- [No Waving](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#no-waving)
- [Min Scale](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#min-scale)
- [Max Scale](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#max-scale)

Параметры материала из панели [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material): 
- [Shader](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#shader)

<br><br/>

## *.details
Параметры объекта из панели [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object) блок `Details`:  
- [No Waving](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#no-waving)
- [Min Scale](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#min-scale)
- [Max Scale](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#max-scale)
- [Detail Index](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#detail-index)

Параметры материала из панели [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material): 
- [Shader](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#shader)

<br><br/>

## level
Параметры объекта из панели [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object) блок `Level`:  
- [Visual Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#type-1)
- [Color Scale: Light/Hemi/Sun](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#color-scale-light-hemi-sun)
- [Color Bias: Light/Hemi/Sun](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#color-bias-light-hemi-sun)
- [Sector Front](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#sector-front)
- [Sector Back](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#sector-back)
- [Controller](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#controller)
- [Light Type](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#light-type)
- [Diffuse](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#diffuse)
- [Specular](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#specular)
- [Ambient](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#ambient)
- [Cutoff Range](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#cutoff-range)
- [Falloff](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#falloff)
- [Constant Attenuation](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#constant-attenuation)
- [Linear Attenuation](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#linear-attenuation)
- [Quadratic Attenuation](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#quadratic-attenuation)
- [Inner Angle Theta](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#inner-angle-theta)
- [Outer Angle Phi](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#outer-angle-phi)

Параметры материала из панели [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material): 
- [Shader](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#shader)
- [Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#material)
- [Texture UV](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#texture-uv)
- [Light Map UV](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#light-map-uv)
- [Light Map 1](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#light-map-1)
- [Light Map 2](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#light-map-2)
- [Light](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#light)
- [Sun](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#sun)
- [Hemi](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#hemi)
- [Suppress Shadows](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#suppress-shadows)
- [Suppress Wallmarks](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material#suppress-wallmarks)

<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
