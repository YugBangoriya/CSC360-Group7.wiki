# Setup and Run Guide

← [Technical Architecture](Technical-Architecture) | [Code Walkthrough](Code-Walkthrough) →

---

## Prerequisites

| Tool | Minimum version | How to check |
|:-----|:----------------|:-------------|
| JDK | 17 | `java -version` |
| Apache Maven | 3.6 | `mvn -version` |

An internet connection is needed on the first build — Maven downloads the JavaFX runtime from Maven Central (~25 MB). Subsequent builds are fully offline.

---

## Clone and Run

```bash
# 1. Clone the repository
git clone https://github.com/YugBangoriya/CSC360-Group7.git

# 2. Enter the project directory
cd CSC360-Group7

# 3. Compile and launch
mvn clean javafx:run
```

The first run takes about a minute while JavaFX is downloaded. After that, subsequent `mvn javafx:run` calls (without `clean`) are much faster.

---

## Why `mvn javafx:run` and Not `java -jar`

JavaFX 11+ ships as a separate module, not bundled with the JDK. Running a fat JAR directly fails with:

```
Error: JavaFX runtime components are missing, and are required to run this application
```

The `javafx-maven-plugin` adds the required `--module-path` and `--add-modules` JVM flags automatically when you use `mvn javafx:run`. If you want to run via plain `java`, you'd need to add those flags yourself — the Maven plugin is simpler.

---

## Using VS Code

1. Install the **Extension Pack for Java**.
2. Open the `CSC360-Group7` folder; wait for the Java Language Server to finish indexing.
3. Open the integrated terminal (`` Ctrl+` ``) and run:

```bash
mvn clean javafx:run
```

> **Do not** use the green Run button on `Main.java`. It bypasses the Maven plugin and hits the module-path error above.

---

## Using IntelliJ IDEA

1. Open as a Maven project (File → Open → select the folder).
2. Let IDEA import the `pom.xml`.
3. Open the Maven tool window (View → Tool Windows → Maven).
4. Run: `Plugins → javafx → javafx:run`

Or in the terminal inside IDEA:

```bash
mvn clean javafx:run
```

---

## Resetting the Data File

The tree is saved at `~/tree_data.ser` (your home directory). To go back to the default Acme Tech Ltd tree:

```bash
# macOS / Linux
rm ~/tree_data.ser

# Windows PowerShell
Remove-Item "$env:USERPROFILE\tree_data.ser"

# Windows Command Prompt
del "%USERPROFILE%\tree_data.ser"
```

Relaunch the app — the default tree regenerates automatically.

---

## Testing the Import Feature

The `docs/sample-data/acme-tech.json` file is an exported copy of the default tree. You can use it to test the import flow without touching any source file:

1. Launch the app.
2. In the **JSON Preview** header, click **Import**.
3. Select `docs/sample-data/acme-tech.json`.
4. Choose **Replace Entire Tree** or **Add as Child Node**.

---

## Dependency Summary (`pom.xml`)

```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <javafx.version>21</javafx.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.openjfx</groupId>
        <artifactId>javafx-controls</artifactId>
        <version>21</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-maven-plugin</artifactId>
            <version>0.0.8</version>
            <configuration>
                <mainClass>com.treeapp.Main</mainClass>
            </configuration>
        </plugin>
    </plugins>
</build>
```

Only `javafx-controls` is declared. It transitively pulls `javafx-base` and `javafx-graphics`. No other third-party library is used anywhere in the project.

---

← [Technical Architecture](Technical-Architecture) | [Code Walkthrough](Code-Walkthrough) →
