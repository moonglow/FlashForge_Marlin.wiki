Start/End G-codes it is a part of mostly all slicer configuration.


[Cura](https://ultimaker.com/software/ultimaker-cura)

Start:
```
G90 ; use absolute coordinates
M140 S{material_bed_temperature_layer_0} ; set bed temp
M190 S{material_bed_temperature_layer_0} ; wait for bed temp
M104 S{material_print_temperature_layer_0} ; set extruder temp
M109 S{material_print_temperature_layer_0} ; wait for extruder temp
G28 ; home all
G92 E0 ;reset extruder position
; useful if you has border clamps
G1 Z5 F800
G1 X0 Y0 F3000
```

End:
```
M140 S0 ; turn off heatbed
M104 S0 ; turn off temperature
M107 ; turn off fan
M84 X Y E ; disable motors
```
---

[PrusaSlicer](https://www.prusa3d.com/prusaslicer/)

Start:
```
G90 ; use absolute coordinates
M140 S[first_layer_bed_temperature] ; set bed temp
M190 S[first_layer_bed_temperature] ; wait for bed temp
M104 S[first_layer_temperature] ; set extruder temp
M109 S[first_layer_temperature] ; wait for extruder temp
G28 ; home all
G92 E0 ;reset extruder position
; useful if you has border clamps
G1 Z5 F800
G1 X0 Y0 F3000
```

End:
```
M140 S0 ; turn off heatbed
M104 S0 ; turn off temperature
M107 ; turn off fan
M84 X Y E ; disable motors
```
---
[Slic3r](https://slic3r.org/)

Start:
```
G90 ; use absolute coordinates
M140 S[first_layer_bed_temperature] ; set bed temp
M190 S[first_layer_bed_temperature] ; wait for bed temp
M104 S[first_layer_temperature_0] ; set extruder temp
M109 S[first_layer_temperature_0] ; wait for extruder temp
G28 ; home all
G92 E0 ;reset extruder position
; useful if you has border clamps
G1 Z5 F800
G1 X0 Y0 F3000
```

End:
```
M140 S0 ; turn off heatbed
M104 S0 ; turn off temperature
M107 ; turn off fan
M84 X Y E ; disable motors
```
