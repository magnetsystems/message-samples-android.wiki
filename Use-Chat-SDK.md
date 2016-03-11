# Use the Chat SDK to add chat to your app in hours.
## Installation
1. Create a new project with Android Studio (or use a existing Android Studio Project)
2. In the root of the project (assume it's under source control with git), run command 
git clone https://github.com/jimxj/mmxchatsdk.git
3. In Android Studio, add mmxchatsdk as a module.
4. Add following repositories in the root build.gradle 
```
  repositories {
    jcenter()
    maven {
      url "https://repo.magnet.com/artifactory/public"
    }

    maven {
      url "http://dev-repo.magnet.com:8081/artifactory/everything"
      credentials {
        username = "pritesh.shah"
        password = "aardvark"
      }
    }

    maven {
      url "https://repo.commonsware.com.s3.amazonaws.com"
    }
    maven {
      url "https://jitpack.io"
    }
  }
```

## Integration with your App

### Initialization
In your Application subclass, init the Max and ChatSDK
```
public class ChatSampleApplication extends MultiDexApplication {

...
 @Override
  public void onCreate() {
    super.onCreate();

    //Initialization of the MagnetMax
    Max.init(this, new MaxAndroidPropertiesConfig(this, com.magnet.chatsdk.sample.R.raw.magnetmax));
    
   //Initialization of Chat SDK 
   ChatSDK.init(this);

```

### Enable incoming message after User Login
```
User.login(email, password, remember, new ApiCallback<Boolean>() {
            @Override
            public void success(Boolean aBoolean) {
                ...
                // Start MMX to enable incoming message
                MMX.start();
               ...
            }

            @Override
            public void failure(ApiError apiError) {
                Logger.error("login", apiError);
            }
        });
```
## SDK components
### ChatListActivity
This activity shows the list of chat current user.
Click on one item will go to ChatActivity
Click on the Floating Action Bar will go to ChooseUserActivity to start a new Chat

### ChatActivity
This activity is the actual chat window where user sends and receives message with other user/users.
Click on "Details" menu will go to 

### ChooseUserActivity
This activity shows the users in the app (be default) who you can choose to start a new chat or add to existing chat.

### ChatDetailsActivity
This activity shows all the members in the chat.
If current user is the creator of the chat, click on the "+" menu item will go to ChooseUserActivity to add more user(s) to the chat

