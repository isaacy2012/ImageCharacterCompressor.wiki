# About 
It is often not possible to send images over messaging applications. A workaround is to use pgm to send pixels as numeric values, but the lack of compression and wastefulness of character encoding with only the alphabet ```[0-9]``` means that the resulting string length of the encoded image is extremely large, as each pixel takes 1 byte.

# High-Level Overview

ICC compresses using a four stage process:

![A flow chart showing the four-stage process ICC uses to character-compress images](https://github.com/isaacy2012/ImageCharacterCompressor/blob/main/wiki/images/ICC_flow_diagram.png)

1. Preprocessing
2. Shape recognition
3. Character encoding
4. Lempel-Ziv 77 compression

Each of these stages ensures that the final length of the character string is minimised, while the original resolution is maintained.
