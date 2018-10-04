# How the memory map works
All of MZ-80x/MZ700/MZ800 have a character VRAM that is not counted in the total memory of the machine.
In most cases it is placed at $D000 and upwards.
All machines except MZ-80K/C have a memory banking system that can change the memory map in different ways. The exact commands to swap the banks differs between the machines.
