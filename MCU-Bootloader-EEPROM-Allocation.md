# Proposal

Use internal Tiva EEPROM to track state across boots.

The Tiva EEPROM has protection mechanisms that allow blocks to be designated as read-only or hidden. This allows the boot logic to keep certain parts private & more secure.

# (WIP) EEPROM Allocation

There is 6K of EEPROM on Tiva, divided into 96 blocks of 16 words (4B). Writes occur at word-level; however, word, half-byte and byte reads are possible. Any parameter that will be updated independently of others will be allocated to a single word for robustness (it will minimize impact if power is lost during a write cycle). Further, blocks will be allocated as required for public, protected, and hidden instances of parameters.