http://bulbapedia.bulbagarden.net/wiki/List_of_glitches_in_Generation_II#Catch_rate_errors  

`engine/events.asm (TryObjectEvent, 623-629)`:
```asm
; Bug: If IsInArray returns nc, data at bc will be executed as code.
	push bc
	ld de, 3
	ld hl, .pointers
	call IsInArray
	jr nc, .nope_bugged
	pop bc
```

`items/item_effects.asm (MasterBall/UltraBall/GreatBall/PokeBall/HeavyBall/LevelBall//LureBall/FastBall/FriendBall/MoonBall/LoveBall/ParkBall, 336-340)`:
```asm
.statuscheck
; This routine is buggy. It was intended that SLP and FRZ provide a higher
; catch rate than BRN/PSN/PAR, which in turn provide a higher catch rate than
; no status effect at all. But instead, it makes BRN/PSN/PAR provide no
; benefit.
```