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

## SDK components



