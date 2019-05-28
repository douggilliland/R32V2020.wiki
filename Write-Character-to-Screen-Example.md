<pre>
; initializing and loading
	ads r5,r0,r0	; start of screen character memory
	ads r8,r0,r0	; clear the character
	lil	r8,0x0048	; ASCII 'H'
	ads	r9,r7,r1
	bra	putChar
; putChar routine
putChar:
	spb	r8			; write character to peripheral bus
	ads	r5,r5,r1	; Go to the next character position	
	ads	r7,r9,r1	; return to calling routine (r9 is the calling address)
</pre>
