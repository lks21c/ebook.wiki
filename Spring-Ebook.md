# JUnit Test Snippet
```JAVA
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = { AppConfig.class }, loader = CompanyAnnotationConfigContextLoader.class)
public class MobileLiveTest {

    @Test
    public void testCode() throws Exception {

    }
}
```