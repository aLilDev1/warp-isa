***Syntax:*** *%SP*  
***Group:*** *Stack Controllers*  
  
***Usage/Description:***  
The register *%SB* points the current highest entry in the stack.  
Equasion to reference: $a = S_b + S_d(S_p \times S_i)$, Where:    
- "a" says what address to reference,  
- "$S_b$" is the stack base,  
- "$S_p$" is the stack pointer,  
- "$S_i$" is the stack entry byte size,  
- "$S_d$" is the stack direction.
    - +1 for up in memory,
	- -1 for down in memory.
	(this is stated by a bit in the *%FLAG* register, see its documentation.)