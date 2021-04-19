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