Professor Suggestions:
* In the buzzer function, to make it easier when modifying, make constants in the beginning (All uppercase for global constants), ex: buzzer_pin = 13 (PPN 13). 
* Also good convention to make all constants start with the part related to 
* clean readNFC function: add a time global constant for how long the NFC times out (default to 5)
* TIMEOUT = 5 for example
* in demo.py add the debug statements "hold a tag..." before calling readNFC
* return None (not false) or UID for successful read in readNFC function
* Look into what IRQ is for NFC module -- will help for when we don't want the NFC module to continuously wait for a tag
