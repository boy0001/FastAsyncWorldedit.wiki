With FAWE you can register your own custom masks to be used in commands.

```Java
FaweAPI.registerMask(String name, Class<? extends CustomMask> mask)
```

Here's an example of a CustomMask implementation
```Java
/**
 * A mask that only applies to blocks with NBT
 */
public class NBTMask extends CustomMask {
    private final Extent extent;

    /**
     * Constructor for custom mask
     * When used in commands, use #custom:<input>
     *
     * @param masks   Any previous masks set (usually from //mask [previous] [thismask]
     * @param input   The input to parse
     * @param context The context (for extent, player etc)
     */
    public NBTMask(List<Mask> masks, String input, ParserContext context) {
        super(masks, input, context);
        this.extent = context.getExtent();
    }

    @Override
    public String description() {
        return null;
    }

    @Override
    public boolean test(Vector vector) {
        return extent.getBlock(vector).hasNbtData();
    }
}

// Will be used in commands e.g. `//gmask #nbt`
FaweAPI.registerMask("nbt", NBTMask.class);
```