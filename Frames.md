MFrames are just basically a wrapped version of GuiScreen that support adding of MComponents natively.
If you need to implement a Gui with GuiContainer then I suggest implementing a custom MFrame.

```java
@SideOnly(Side.CLIENT)
public final class MCFXExampleFrame
extends MFrame{
    public MCFXExampleFrame(){
        this.add(new MButton("Hello World"));
    }
}
```