This page was not created by the owner - but I wanted to document how I upgraded my task for the Apple 1.6 Bundler to this so below are my examples:

Below is what my Maven Config looks like in Java 1.7, those are the changes I needed to make:
1. plugin.configuration.dictionaryFile - the 1.6 bundler required a full path.  This bundler uses the velocity engine and so needs to use a relative path to your resources. Be confident you even need this - I had overwritten it in 1.6 to include retina support, but this is now in the default Info.plist
2. plugin.configuration.javaApplicationStub - no longer needed.

```
<plugin>
  <groupId>io.github.appbundler</groupId>
  <artifactId>appbundle-maven-plugin</artifactId>
  <version>1.0-SNAPSHOT</version>
  <configuration>
    <mainClass>net.chaosserver.timelord.swingui.Timelord</mainClass>
    <dictionaryFile>Info.plist</dictionaryFile>
    <iconFile>${basedir}/src/main/resources/timelord.icns</iconFile>
    <jvmVersion>1.5+</jvmVersion>
  </configuration>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>bundle</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

Compare to Java 1.6 (the Apple App Bundler):
```
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>osxappbundle-maven-plugin</artifactId>
  <version>1.0-alpha-2</version>
  <configuration>
    <mainClass>net.chaosserver.timelord.swingui.Timelord</mainClass>
    <dictionaryFile>${basedir}/src/main/resources/Info.plist</dictionaryFile>
    <iconFile>${basedir}/src/main/resources/timelord.icns</iconFile>
    <javaApplicationStub>${basedir}/src/main/resources/JavaApplicationStub</javaApplicationStub>
    <jvmVersion>1.5+</jvmVersion>
  </configuration>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>bundle</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```