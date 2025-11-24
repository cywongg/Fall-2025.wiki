~~~c
int reverse_assemble (row_of_memory* memory)
{
  /* if you use binary constants, they should be proceeded by a 0b as in 0b011 for decimal 3 */
	/* without the 0b, constants with leading zeroes will be considered octal constants, not binary */
	/* hex constants starting with 0x can also be used */
	row_of_memory* curr = memory;
	while (curr != NULL){
		// check if the node address is in code region
		int code_region_lower_bound = 0x0000;
		int code_region_upper_bound = 0x1FFF;
		if (curr->address > code_region_lower_bound && curr->address < code_region_upper_bound) {
			int opcode = 0b0001;
			unsigned short most_sig_4_bits = (curr->contents >> 12) & 0xF;
			// TOCHECK:can I compare 2 numbers like so?
			if (most_sig_4_bits = opcode) {
				// translate the contents field into the human-readable instruction mnemonic
				// allocate space to hold the instruction string
				// store the string into the assembly field
			}
		}
		//TOCHECK: knowing pointer = pointer +1 doesn't work, then does this work?
			// what's the underlying concepts behind?
		curr = curr->next;
	}
	return 0 ;
}
<img width="966" height="126" alt="image" src="https://github.com/user-attachments/assets/eecb66be-2c89-49a1-bc56-88632794469e" />

~~~