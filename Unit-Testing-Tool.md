### JUNIT5-Unit Testing Tool:
Lets’ create  unit test class in app>src>test>java
@RunWith(MockitoJUnitRunner.class)
public class LoginUnitTest {

private static final String FAKE_STRING = "Login was successful";

@Mock
Context mMockContext;
@Testpublic void readStringFromContext_LocalizedString() {
LoginActivity myObjectUnderTest = new LoginActivity(mMockContext);
// ...when the string is returned from the object under test...String result = myObjectUnderTest.validate("user","user");
// ...then the result should be the expected one.assertThat(result, is(FAKE_STRING));}
}

In the login class validate method returns a string based on user’s input. If the username and password is user, it should return Login was successful else invalid login.
The FAKE_STRING in login unit test class is a constant string used to confirm the result of my method validate(). So assert That(result, is(FAKE_STRING)) simply means, assert that the result of my validate method is the same as my expected result which is FAKE_STRING.

![](https://github.com/tonmoy33/CSE327-Group10/blob/main/Unit%20Test%20(Anika).PNG)

There are three main types of testing on android. The three types of testing are Local unit test, Instrumental test, UI test. Unit Test: Local Computer, Java virtual machine(JVM), Very fast Unit test tool are JUnit5, Mockito 
## Instrumental Test:
Similar to local unit test, Need a real devise or emulator Instrumental test tool are JUnit4, MockitoUI 

![](https://github.com/tonmoy33/CSE327-Group10/blob/main/Unit%20Test(Tonmoy)1.PNG)

## Test:
Simulate a person using appLiterally using widgets Real devise or emulatorUI test tool is Expresso

![](https://github.com/tonmoy33/CSE327-Group10/blob/main/Unit%20Test%20(Tonmoy)2.PNG)

