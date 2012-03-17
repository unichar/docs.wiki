**Character Code Concept for character Head/Face**

Similar to Mass Effect, we’ll have a set of 3 numbers and/or letters for each facial morph option. Each set can contain a combination of numbers 1-9 and/or letters of the alphabet A-Z.

**Possible Customization Facial Sliders**

Each facial feature will have a slider value linked to them. Most of the sliders will have a range between -1 to 1 and affect either the size or the position of the specific topology. 

**Hair**

* Hair Style [0-9/A-Z]
* Facial Hair Style [0-9/A-Z]
* Hair Color [0-9/A-Z]

**Skin**

* Color [0-9/A-Z]
* Markings/Tattoos [0-9/A-Z]
* Accessories [0-9/A-Z]

**Head/Eyes/Eyebrows/Nose/Ears/Mouth/Chin/Jaw/Cheeks**

* Height [0-9/A-Z]
* Depth [0-9/A-Z]
* Width [0-9/A-Z]


Draft of the character creator output: 

	mesh
		base: ["alien", "real-woman", "real-man", "cartoon-man"]
		hair: ["afro"]
		hair_facial: ["beard"]
		eyes: ["squint", "sleepy"]
		brows: [...]
		mouth: ["fat-lips","thin-lips","upper-lip-Fat"]
	colors
		skin
		hair
	attributes
		aging: 0
		fat: 0
	morphs
		eyes_size: 0
		eyes_pos: [x,y,z]
		eyes_rotation: 0
		neck_wide: 0
		cheek_size: 0
		cheek_pos: [x,y,z]
		ears_size: 0
		ears_pos: [x,y,z]
		brows_size: 0
		brows_pos: [x,y,z]
		jaw_size: 0
		jaw_pos: [x,y,z]
		mouth_size: 0
		mouth_pos: [x,y,z]
		nose_size: 0
		nose_pos: [x,y,z]
		nose_bridge: 0
		nose_tip: 0
		nose_tip_pos: [x,y,z]
		forehead_size: 0
		forehead_angle: 0
	textures
		skin_complexion 
		skin_scar
		skin_tatoo
		hair

**Example Character Saved Code:**

A13.5T2.7H2.8B9.R61.90T.83M.F07.31W.C8X.G6S

The above code can then be entered at the start of a compatible game and will load the character head/facial settings.

