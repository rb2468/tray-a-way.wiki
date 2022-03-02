Professor Suggestions:
* In the buzzer function, to make it easier when modifying, make constants in the beginning (All uppercase for global constants), ex: buzzer_pin = 13 (PPN 13). 
* Also good convention to make all constants start with the part related to 
* clean readNFC function: add a time global constant for how long the NFC times out (default to 5)
* TIMEOUT = 5 for example
* in demo.py add the debug statements "hold a tag..." before calling readNFC
* return None (not false) or UID for successful read in readNFC function
* Look into what IRQ is for NFC module -- will help for when we don't want the NFC module to continuously wait for a tag
* Load cell needs a few constants for calibration procedure, should go in a configuration file (have values for configuration), ex: YAML file, JSON file (design a configuration file with one of these options)
* When designing UI, we need advanced setting page where we go into the configuration file and adjust the calibration values
* Part of the UI is changing the settings, for example: volume on or not, what email to send values to
* Have a setup that applies calibration to the file 
* Have a UI that has calibrate step 1, step 2, etc since the user won't be going directly to the terminal to make edits

