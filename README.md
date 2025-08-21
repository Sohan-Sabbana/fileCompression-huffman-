# fileCompression-huffman-

```markdown
# FileCompression—Huffman Coding Utility
A simple C++ implementation of Huffman Coding for lossless file compression.
```

### Overview

```markdown
This project demonstrates file compression using the Huffman algorithm. It reads a file byte-by-byte, builds a frequency table, constructs a Huffman Tree, generates variable-length prefix codes, and writes compressed output in a space-efficient bit-packed format.
```

### Features

```markdown
- **Lossless compression** — perfect reconstruction is guaranteed.
- **Linked list–based frequency sorting** implemented to build the Huffman Tree.
- **Bit-level output** — writes compressed data bit by bit using a buffer.
- **Customizable file naming** — automatically appends a compressed extension.
```

### File Structure

```markdown
- `main.cpp` — Or main source file containing:
    - Symbol frequency collection (`addSymbol`)
    - Huffman Tree construction (`makeTree`)
    - Code generation (`genCode`)
    - File reading/writing loops
    - Header and compressed data writing (`writeHeader`, `writeCode`)
- `compression.h` — Contains necessary definitions, e.g.:
    - `compressed_extension`
    - Variable types such as `codeTable`
    - Constants like `MAX`, global variables (e.g. `N`, `padding`)
- Additional `.cpp / .h` files (if present) can be listed similarly.
```

### How It Works

```markdown
1. **Frequency Counting**  
   Reads the input file and tallies character frequencies in a sorted linked list.

2. **Tree Construction** (`makeTree`)  
   Combines two lowest-frequency nodes into a parent node, reinserts into the list, until a single tree root remains.

3. **Code Generation** (`genCode`)  
   Traverses the Huffman Tree recursively, assigning codes: '0' for left branches, '1' for right.

4. **Header Writing** (`writeHeader`)  
   Outputs metadata:
   - Number of unique symbols and their codes
   - Padding count to byte-align the compressed bitstream

5. **Bit-Level Compression** (`writeBit`)  
   Packs bits into bytes—buffering until full (8 bits), then writes to output, ensuring no wasted space.
```

### Usage

```bash
# Build (assuming g++ compiler)
g++ main.cpp -o huffman_compress

# Compress a file:
./huffman_compress input.txt

# The program auto-generates output filename, e.g., input.txt.huf
```

### Example

```text
Original file: 1,000 bytes  
Compressed file: ~520 bytes  
 ~48% size reduction (actual ratio depends on file content and frequency distribution)
```

### Limitations & To-Do

```markdown
- **Typos in code**: e.g., `gencode` vs `genCode`, `witeHeader` vs `writeHeader`, `pinttf` vs `printf`.
- **Memory management**: dynamically allocated codes using `malloc`/`new` are not freed.
- **Feature Ideas**:
  - Support decompression with reading the header, rebuilding tree, and decoding bitstream.
  - Improve modularity by separating components into multiple `.cpp` and `.h`.
  - Enhance CLI with options for specifying output filename, verbosity levels.
  - Add unit tests, handle binary files more robustly, support Unicode input.
```


