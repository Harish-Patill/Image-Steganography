# Image-Steganography (LSB Technique)

A command-line tool that hides a secret text file inside a 24-bit BMP image
by encoding its bits into the **Least Significant Bit (LSB)** of each pixel
byte — the image looks visually identical, but silently carries hidden data.

## How it works

Every pixel in a 24-bit BMP is stored as 3 bytes (Blue, Green, Red). Flipping
the last bit of a byte changes the color value by at most 1/255 — invisible
to the human eye. By replacing one LSB per image byte with one bit of secret
data, the image can carry roughly `width × height × 3` bits (image capacity
in bytes ÷ 8) of hidden payload.

### Encoding flow

1. **Validate arguments** — checks the source is a `.bmp`, the secret file is
   a `.txt`, and (optionally) a destination `.bmp` name.
2. **Open files** — source image, secret file, and destination image.
3. **Check capacity** — confirm the image has enough LSBs to hold:
   - a magic string (used to mark the image as "stegged")
   - the secret file's extension size + extension
   - the secret file's size
   - the secret file's actual data
4. **Copy the 54-byte BMP header** as-is from source to destination.
5. **Encode, in order, into the image's pixel data:**
   - Magic string (`#*`) — lets the decoder recognize a stegged image
   - Length of the secret file's extension
   - The extension itself (e.g. `.txt`)
   - Size of the secret file's data
   - The secret file's data itself, byte by byte, bit by bit
6. **Copy any remaining image bytes** unchanged after the encoded region.

Each byte of secret data is spread across 8 image bytes — one secret bit
per image byte, written into that byte's LSB.

### Decoding flow (planned)

The decoder reverses the process: read the magic string to confirm the image
is stegged, reconstruct the extension length/extension/data size from the
LSBs, then reconstruct the secret file's data bit by bit and write it back
out to a new file.

## Project structure

```
├── main.c        # Entry point — parses -e/-d and dispatches to encode/decode
├── encode.h/.c    # Encoding: arg validation, file I/O, LSB embedding
├── decode.h/.c    # Decoding (not yet implemented)
├── types.h        # Shared enums: Status (e_success/e_failure), OperationType
├── common.h       # Shared constants (e.g. MAGIC_STRING)
```

## Usage

```bash
./stego -e <source.bmp> <secret.txt> [destination.bmp]
./stego -d <stego_image.bmp> [output_secret_file]
```

- `destination.bmp` defaults to `destination.bmp` if not supplied.
- Example:
  ```bash
  ./stego -e beautiful.bmp secret.txt encoded.bmp
  ```

## Current status

This project is a work in progress. What's implemented so far:

- [x] Argument parsing and validation (`read_and_validate_encode_args`)
- [x] File opening with error handling (`open_files`)
- [x] Reading image width/height from the BMP header to compute capacity
      (`get_image_size_for_bmp`)
- [ ] Capacity check (`check_capacity`)
- [ ] BMP header copy (`copy_bmp_header`)
- [ ] Magic string / extension / size / data encoding functions
- [ ] LSB bit-encoding helper (`encode_byte_to_lsb`, `encode_size_to_lsb`)
- [ ] Full encode driver (`do_encoding`)
- [ ] Decoding module (`decode.c` / `decode.h`) — not started
- [ ] `main.c`: fix operation-type dispatch bug and wire up decode path

## Concepts demonstrated

- Binary file I/O and manual parsing of the BMP file format
- Bitwise manipulation (bit masking/setting for LSB steganography)
- Modular, multi-file C project structure with clean header separation
- Command-line argument parsing and input validation
