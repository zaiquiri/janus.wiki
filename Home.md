Welcome to the janus wiki!

Janus helps you test that all implementations of interfaces in your project are fulfilling their proper contracts.  Janus will find all implementations of an interface in your project and run your interface tests on all possible instantiations of those classes.

To run Janus:
* Create a test class for your interface
* Set the base package you would like Janus to search
* Mark your interface as ```@UnderTest```
* Set your test to ```@RunWith(Janus.class)```

```
@RunWith(Janus.class)
@JanusOptions(
        basePackage = "org.janvs.samples"
)
public class BubblableTest {

    @UnderTest
    private Bubblable bubble;

    @Test
    public void shouldAdd() {
        String string = bubble.bubblify("bubble");
        assertNotNull(string);
    }
```