# How to start Zinc development build

1. Clone the repository

   ```bash
   git clone https://github.com/lockieluke/Zinc.git --recursive
   // or using GitHub CLI
   gh repo clone lockieluke/Zinc -- --recursive
   ```

2. Navigate into the directory

   ```bash
   cd Zinc
   ```

3. Install all dependencies(Zinc has switched to **Yarn** package manager!)

   ```bash
   yarn install
   ```

4. Build OpenJDK with this [guide](https://github.com/lockieluke/Zinc/wiki/Guide-on-building-OpenJDK-for-Zinc-Native) or
   download OpenJDK yourself and put the `lib`, `bin` folders into the newly created `java` folder under the project
   directory

5. Compile SCSS files with `sass`

   ```bash
   sass .
   ```

6. Create a development license named `devLicense.json` (If you don't make your own development license, you won't be
   able to launch Zinc in development mode)

7. Enter development information like this

   ```json
   {
     "name": "Lockie Luke",
     "gitRepo": "https://www.github.com/lockieluke"
   }
   ```

8. Start Zinc! (It compiles TypeScript files automatically now)

   ```bash
   yarn start
   ```