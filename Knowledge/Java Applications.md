Example: [[MangaPagesSplitter]]
## Running Java like a script

- Install Java JDK
- Set environment variable JAVA_HOME and add JAVA_HOME/bin to path
- Write a java public static class with a "main" method in a ClassName.java file
- In a command console run "javac ClassName.java", this will create a class file
- In a command console run "java ClassName", this will run the main method like a script
Bonus: in order to have something to click instead of running a command for last step, create a batch file (coolName.bat) containing:
```bat
@echo off
echo This is running ClassName
java -cp . ClassName
pause
```

If the script needs additional libraries , it is possible to add the jar files and point to them in the java -cp command line just before the name of your class.

## Running with Maven
As soon as you don't use JDK only, but also need some libraries with dependencies etc. it is recommended to use Maven. 

Organize your project structure like this:

```
project-root/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── RarImageSplitter.java
└── target/  (will be created by Maven)
```

Create a pom.xml file.

Install Maven:
- Download from: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)
- Add to your system PATH
- Verify installation with: `mvn -version`

Build a JAR file:
`mvn clean package` or `mvn clean install`

Run the program:
`java -jar target/rar-image-splitter-1.0-SNAPSHOT-jar-with-dependencies.jar`


## Using IntelliJ

[IntelliJ](https://www.jetbrains.com/idea/) has the strongest reputation on the IDE scene, for Java.
There is a free "Community" version, and a pro version. The pro version is the default download on the website so be careful.

There are several ways to run this Java application from IntelliJ IDEA:
#### Method 1: Direct Run
1. Make sure `src/main/java/MangaPagesSplitter.java` is open in the editor
2. Look for the green "play" button in the gutter margin next to the `main` method
3. Click this button and select "Run MangaPagesSplitter.main()"

#### Method 2: Create a Run Configuration
1. Go to **Run → Edit Configurations...**
2. Click the **+** button and select **Application**
3. Configure the settings:
   - Name: `MangaPagesSplitter`
   - Main class: `MangaPagesSplitter`
   - Module: `MangaPagesSplitter`
4. Click **Apply** then **OK**
5. Now run using **Run → Run 'MangaPagesSplitter'** or the run button in the toolbar

#### Method 3: Use the keyboard shortcut
- Press `Shift+F10` (Windows/Linux) or `Control+R` (Mac) while in the main file

#### Before Running
Make sure all Maven dependencies are properly loaded. If you encounter any issues with missing dependencies:
1. Right-click on the project in the Project Explorer
2. Select **Maven → Reload Project**

This will ensure the Junrar dependency is correctly loaded before running the application.


## Code Signing

For testing/personal use, create a self-signed certificate:

```bash
keytool -genkey -alias signkey -keystore keystore.jks -keyalg RSA -keysize 2048 -validity 365
```

This will prompt you for:
- Keystore password
- Personal info (name, organization, etc.)
- Key password

Store the keystore.jks file in a secure location in your project (e.g., in a `certs` folder).

To avoid putting passwords in your pom.xml:

1. Create a file `settings.xml` in your `.m2` directory:

```xml
<settings>
  <profiles>
    <profile>
      <id>code-signing</id>
      <properties>
        <signing.keystore>${basedir}/certs/keystore.jks</signing.keystore>
        <signing.alias>signkey</signing.alias>
        <signing.storepass>storepassword</signing.storepass>
        <signing.keypass>keypassword</signing.keypass>
      </properties>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>code-signing</activeProfile>
  </activeProfiles>
</settings>
```

1. Then use exec plugin to run Windows SDK's signtool to sign the exe file using references to these properties in your pom.xml:

```xml
<!-- Allows to execute external program during maven build -->  
<!-- To sign the app -->  
<plugin>  
  <groupId>org.codehaus.mojo</groupId>  
  <artifactId>exec-maven-plugin</artifactId>  
  <version>3.5.0</version>  
  <executions>  
    <execution>  
      <id>sign-exe</id>  
      <phase>package</phase>  
      <goals>  
        <goal>exec</goal>  
      </goals>  
      <configuration>  
        <executable>signtool</executable>  
        <arguments>  
          <argument>sign</argument>  
          <argument>/f</argument>  
          <argument>${signing.keystore}</argument>  
          <argument>/p</argument>  
          <argument>${signing.storepass}</argument>  
          <argument>/fd</argument>  
          <argument>SHA256</argument>  
          <argument>/tr</argument>  
          <argument>http://timestamp.sectigo.com</argument>  
          <argument>/td</argument>  
          <argument>SHA256</argument>  
          <argument>/d</argument>  
          <argument>MangaPagesSplitter</argument>  
          <argument>${project.build.directory}\MangaPagesSplitter.exe</argument>  
        </arguments>  
        <skip>${skip.signing}</skip>  
      </configuration>  
    </execution>  
  </executions>  
</plugin>
```

This approach keeps sensitive information out of your version control system.


Running the command manually after build:

Note: We can convert JKS to PKCS12:
```shell
keytool -importkeystore -srckeystore "G:\Nodes Network\Projets\Split double pages manga 2025\MangaPagesSplitter\certs\keystore.jks" -destkeystore certificate.pfx -srcstoretype JKS -deststoretype PKCS12 -srcstorepass ardacreation -deststorepass ardacreation -srcalias mykey -destalias mykey -srckeypass ardacreation -destkeypass ardacreation
```
Too many arguments it seems, only use:
```shell
keytool -importkeystore -srckeystore "G:\Nodes Network\Projets\Split double pages manga 2025\MangaPagesSplitter\certs\keystore.jks" -destkeystore certificate.pfx -srcstoretype JKS -deststoretype PKCS12 -srcstorepass ardacreation -deststorepass ardacreation -destkeypass ardacreation

Importing keystore G:\Nodes Network\Projets\Split double pages manga 2025\MangaPagesSplitter\certs\keystore.jks to certificate.pfx...
Entry for alias signkey successfully imported.
Import command completed:  1 entries successfully imported, 0 entries failed or cancelled
```

Then
```shell
signtool sign /f "G:\Nodes Network\Projets\Split double pages manga 2025\MangaPagesSplitter\certs\certificate.pfx" /p ardacreation /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /d "MangaPagesSplitter" MangaPagesSplitter.exe
```
Could also use http://timestamp.sectigo.com
Errors occurred because of my firewall blocking timestamp request.

Note it does work with JKS:
```shell
signtool sign /f "G:\Nodes Network\Projets\Split double pages manga 2025\MangaPagesSplitter\certs\keystore.jks" /p ardacreation /t http://timestamp.digicert.com /d "MangaPagesSplitter" /fd SHA256 MangaPagesSplitter.exe
Done Adding Additional Store
Successfully signed: MangaPagesSplitter.exe
```

***
#java #coding