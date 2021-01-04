# How to build Zinc for production?

As you may probably know Zinc has a module called Zinc Native which is written in Java and depends on Java Runtime(aka OpenJDK), so building Zinc for production and distribute it to others may not be that simple.  Normal Electron applications can be built by using the `electron-packager . <App Name>` but Zinc's Java runtime cannot be bundled into ASAR and native JAR files need to be packed outside the ASAR as well.  That's why we need extra steps to build Zinc.



#### Build prerequisites

- [OpenJDK 15](https://jdk.java.net/15/)(recommended) installed and is added to PATH
- [Python](https://www.python.org/)(If you are using method 2) and is added to PATH
- [NodeJS](https://nodejs.org/en/) (It is required for developing Zinc although it is not used in this guide)]
- [Yarn](https://yarnpkg.com/)

#### Method 1 - Manual

1. Run yarn command to build Zinc without `asar `and the build should appear in a folder named `builds`

   ```shell
   yarn build-win
   ```

2. Move the `java` and `native` folders out of `app` folder(`Zinc-win32-x64/resources/app`) and move them to `Zinc-win32-x64`

3. Delete TypeScript files, configuration files in `app` folder(Usually you just need to keep `artwork, dist, node_modules, pages, window-ui and package.json`)

4. Remove `typescript` folder in `node_modules` to reduce size

5. Pack `app` folder with `asar`

   ```shell
   asar pack app app.asar
   ```

#### Method 2 - Automatic (Make sure python is installed, only works on Windows currently)

1. Make sure you have the latest development scripts

   ```shell
   yarn update-submodules
   ```

2. Build Zinc with prebuilt python script and execute it with a yarn command and your build should appear in the `builds` folder

   ```shell
   yarn build
   ```