Used for debugging/troubleshooting

* Top 2 digits are OpCode
* Bottom 2 digits are Instruction Address

=== Sample Code ===

<pre>
;
; wr7Seg8Dig
; The digits of the seven segment display
; r8 is the long value to put on the display
;

wr7Seg8Dig:
	push	PAR
	lix		PAR,0x3000	; Seven Segment Display port
	spl		r8			; Output bit
	pull	PAR
	pull	PC
</pre>
