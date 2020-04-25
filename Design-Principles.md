# General Design 📏
- Try to maintain a top down structure for design. E.G: A creates B, B consumes A for it's dependent actions.
- Keep control on the upper layers to have highest level overview of the program flow and data to better arrange the application.
- Prefer composition over inheritance.
- Prefer delegates for binding behavior instead of virtual functions.
- Keep types as lean and "unassuming" as possible, this means to leave more functionality exposed to the end user as possible for them to do what they intend instead of hiding details and storing state which is usually not needed.

# Access patterns 🔀
- Don't store pointers to objects which will be acted upon without the owner of the object storing the pointer knowing. Ask for said pointer to object as a parameter in functions that require it to make it's use explicit also saving space.

# Data 📜
- Preferably, only store in classes data that can't be given from the outside, if type is only intended for short time(stack) and brings much more simplicity to the interface, this can be forgiven.

# Performance ⚡
- When debating speed vs memory use prefer speed specially on hot paths, keep in mind to still arrange data in a cache conscious way since data is the CPU's bottleneck.

# Multithreading 🚥
- Manage locking only from functions which will be called from outside, try to have the highest view possible.