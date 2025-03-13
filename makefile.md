

## conditional on rose-compiler's status

run a ROSE-based translator only if rose-compiler works first.

```
$(OUTPUT_DIR)/rose_%.C: $(INPUT_DIR)/%.C $(TRANSLATOR)
        mkdir -p $(dir $@)
        ERR_LOG=$(OUTPUT_DIR)/rose_$(notdir $<).err; \
        rose-compiler -c -I$(dir $(realpath $<)) -I$(ROSE_HOME)/include $< -o /dev/null 2> $$ERR_LOG || \
        { echo "Compilation with rose-compiler failed for $<, see $$ERR_LOG"; touch $@; exit 0; } \
        && ./$(TRANSLATOR) -c -I$(dir $(realpath $<)) -I$(ROSE_HOME)/include $< -o $@ || \
        { echo "Translator failed for $<, see $$ERR_LOG"; exit 1; }

# fix the output file path for rose-compiler? 

$(OUTPUT_DIR)/rose_%.C: $(INPUT_DIR)/%.C $(TRANSLATOR)
        mkdir -p $(dir $@)
        ERR_LOG=$(OUTPUT_DIR)/rose_$(notdir $<).err; \
        rose-compiler -c -I$(dir $(realpath $<)) -I$(ROSE_HOME)/include $< -o $@ 2> $$ERR_LOG || \
        { echo "Compilation with rose-compiler failed for $<, see $$ERR_LOG"; touch $@; exit 0; } \
        && ./$(TRANSLATOR) -c -I$(dir $(realpath $<)) -I$(ROSE_HOME)/include $< -o $@ || \
        { echo "Translator failed for $<, see $$ERR_LOG"; exit 1; }
```