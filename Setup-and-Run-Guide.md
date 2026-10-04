# Setup and Run Guide

← [Technical Architecture](Technical-Architecture) | [Code Walkthrough](Code-Walkthrough) →

---

## Before You Start

You need two things installed on your machine:

| Tool | Minimum version | How to check |
|:-----|:----------------|:-------------|
| JDK (Java Development Kit) | 17 | Open a terminal and run `java -version` |
| Apache Maven | 3.6 | Open a terminal and run `mvn -version` |

You also need an internet connection the first time you run the project — Maven downloads the JavaFX runtime (~25 MB) from the internet automatically. After that, it works offline.

---

## Run Grove

```bash
# 1. Get the code
git clone https://github.com/YugBangoriya/CSC360-Group7.git

# 2. Go into the project folder
cd CSC360-Group7

# 3. Build and run
mvn clean javafx:run
```

That is all. The first run takes about a minute. After that, `mvn javafx:run` (without `clean`) starts much faster.

---

## Why the Maven Command, Not the Run Button?

JavaFX is not bundled with the JDK anymore (since Java 11). It lives as a separate module that Maven downloads for you. When you run the app through Maven, the plugin automatically adds the required `--module-path` and `--add-modules` flags to the JVM. If you try to run it directly — by clicking the green Run button in VS Code or IntelliJ — Java starts without those flags and you get:

```
Error: JavaFX runtime components are missing, and are required to run this application
```

The Maven command always works. Stick to it.

This came up during Session 6, when the professor walked through what Maven does during a build — it is not just a download tool, it configures the full launch environment.

---

## VS Code

1. Install the **Extension Pack for Java** from the VS Code marketplace.
2. Open the `CSC360-Group7` folder in VS Code.
3. Wait for the Java Language Server to finish indexing (bottom-right spinner).
4. Open the integrated terminal with `` Ctrl+` `` and run:

```bash
mvn clean javafx:run
```

Do **not** use the green Run button on `Main.java`. It bypasses Maven and hits the module-path error.

---

## IntelliJ IDEA

1. Open the project with **File → Open** and select the folder (not a specific file).
2. IDEA will detect the `pom.xml` and import the Maven project automatically.
3. Open the Maven tool window (**View → Tool Windows → Maven**).
4. Under **Plugins → javafx**, double-click `javafx:run`.

Or just use the terminal inside IDEA:

```bash
mvn clean javafx:run
```

---

## Resetting Your Data

Grove saves your tree to `~/tree_data.ser` in your home directory. To go back to the built-in sample tree:

```bash
# macOS or Linux
rm ~/tree_data.ser

# Windows (PowerShell)
Remove-Item "$env:USERPROFILE\tree_data.ser"

# Windows (Command Prompt)
del "%USERPROFILE%\tree_data.ser"
```

Relaunch Grove — the default Acme Tech Ltd tree reappears automatically.

---

## Testing the Import Feature

The file `docs/sample-data/acme-tech.json` is an exported copy of the built-in default tree. It is there so you can test import without changing any source files:

1. Launch Grove.
2. In the JSON Preview header, click **Import**.
3. Select `docs/sample-data/acme-tech.json`.
4. Choose **Replace Entire Tree** or **Add as Child Node** and confirm.

---

## The `mvnw.cmd` File

You may notice a `mvnw.cmd` file in the repository. This is a Maven wrapper — it is supposed to download Maven automatically if you do not have it installed. However, it only works if the `tools\maven\` folder is also present locally, which is not committed to the repository. On a fresh clone it falls back to your system Maven anyway. Install Maven normally and use `mvn` directly as shown above.

---

← [Technical Architecture](Technical-Architecture) | [Code Walkthrough](Code-Walkthrough) →
