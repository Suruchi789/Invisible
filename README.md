# Invisible Cloak

A Python project that makes a coloured cloth look invisible
on camera, like a film special effect.

## How it works
1. The camera saves a picture of the empty background.
2. The program finds the cloak's colour in each frame.
3. It replaces that area with the saved background.

## Run it
    pip install opencv-python numpy
    python clock.py
Use a red cloth. Keep the camera still, and stay out of
view for the first few seconds while it saves the background.

