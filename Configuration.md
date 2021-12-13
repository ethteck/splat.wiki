# Configuration

Splat has various options for configuration, all of which are listed under the `options` section of the yaml file.

### asset_path
Path to output split asset files.

#### Usage
```yaml
asset_path: path/to/assets/folder
```

#### Default
`assets`


### asm_path
Path to output split assembly files.

#### Usage
```yaml
asm_path: path/to/asm/folder
```

#### Default
`asm`


### auto_all_sections
When set to `True`, will automatically add `all_` types into every `group`. This is only done for a section in a group if no other manual declarations for that section exist. For example, if you have 30 `.c` files in a `group` and a `.data` segment later on for one of them, `auto_all_sections` will *not* interfere with the `.data` subsegment. If you remove this `.data` subsegment, **splat** will use `auto_all_sections` to implicitly add `.data` subsegments for all of your code objects behind the scenes.

This feature is again particularly helpful for [.bss](https://en.wikipedia.org/wiki/.bss) support, as it will create `bss` linker entries for every file in your project (assuming you don't have any manual .bss subsegments) - this eliminates the need to create dummy `bss` subsegments just for the sake of configuring the linker script.

#### Usage
```yaml
auto_all_sections: True
```

#### Default
`True`


### base_path
Path that all other configured paths are relative to.

#### Usage
```yaml
base_path: path/to/base/folder
```

#### Default
`.`


### build_path
Path that built files will be found. Used for generation of the linker script.

#### Usage
```yaml
build_path: path/to/build/folder
```

#### Default
`build`


### cache_path
Path to splat cache

#### Usage
```yaml
cache_path: path/to/splat/cache
```

#### Default
`.splat_cache`


### compiler
Compiler used to build the binary. Acceptable values are `IDO` and `GCC`. Note that if you are working on a game that was build using KMC GCC, use the IDO option and [this](https://github.com/farisawan-2000/asm-processor.git) fork of `asm-processor`.

#### Usage
```yaml
compiler: IDO
```

#### Default
`ido`


### create_elf_section_list_auto
If `True`, write elf sections (not subsections) list to file.

#### Usage
```yaml
create_elf_section_list_auto: True
```

#### Default
`False`


### create_undefined_funcs_auto
If `True`, splat will generate an `undefined_funcs_auto.txt` file.

#### Usage
```yaml
create_undefined_funcs_auto: False
```

#### Default
`True`


### create_undefined_syms_auto
If `True`, splat will generate an `undefined_syms_auto.txt` file.

#### Usage
```yaml
create_undefined_syms_auto: False
```

#### Default
`True`


### elf_section_list_path
Path to file containing elf section list.

#### Usage
```yaml
elf_section_list_path: path/to/elf_sections
```

#### Default
`elf_sections.txt`


### endianess
Endianess of binary. Options are `little` and `big`.

#### Usage
```yaml
endianess: little
```

#### Default
If platform is PSX, `little`, otherwise `big`


### extensions_path
If you are using splat extension(s), this is the path they will be loaded from.

#### Usage
```yaml
extensions_path: path/to/extensions/folder
```

#### Default
`tools/splat_ext`


### generated_c_preamble
String that is placed before the contents of newly-generated c files.

#### Usage
```yaml
generated_c_preamble: #include "header.h"
```

#### Default
`#include "common.h"`


### generated_s_preamble
String that is placed before the contents of newly-generated assembly (`.s`) files.

#### Usage
```yaml
generated_s_preamble: .set fp=64
```


### header_encoding
Used to specify what encoding should be used used when parsing the N64 ROM header.

#### Default
`ASCII`


### ld_script_path
Path to output ld script.

#### Usage
```yaml
ld_script_path: path/to/ld/script.ld
```

#### Default
`{basename}.ld`


### linker_symbol_header_path
Path to output a header containing linker symbols.

#### Usage
```yaml
linker_symbol_header_path: path/to/linker_symbol_header
```

### platform
The target platform for the binary. Options are `N64`, and `PSX`.

#### Usage
```yaml
platform: PSX
```

#### Default
`N64`


### src_path
Path to split `.c` files.

#### Usage
```yaml
src_path: path/to/src/folder
```

#### Default
`src`


### subalign
Sub-alignment (in bytes) of sections.

#### Usage
```yaml
subalign: 4
```

#### Default
`16`


### symbol_addrs_path
Path to file containing user-defined symbols.

#### Usage
```yaml
symbol_addrs_path: path/to/symbol_addrs
```

#### Default
`symbol_addrs.txt`


### target_path
Path to target binary.

#### Usage
```yaml
target_path: path/to/target/binary
```

#### Default
Path to the binary that was used as the input to `create_config.py`


### undefined_funcs_auto_path
Path to file containing automatically defined functions.

#### Usage
```yaml
undefined_funcs_auto_path: path/to/undefined_funcs_auto.txt
```

#### Default
`undefined_funcs_auto.txt`


### undefined_syms_auto_path
Path to file containing automatically defined symbols.

#### Usage
```yaml
undefined_syms_auto_path: path/to/undefined_syms_auto.txt
```

#### Default
`undefined_syms_auto.txt`


### use_legacy_include_asm
If `True`, generate c files using the longer `INCLUDE_ASM` macro. This is defaulted to `True` to by-default support projects using the longer macro.

#### Usage
```yaml
use_legacy_include_asm: False
```

#### Default
`True`
