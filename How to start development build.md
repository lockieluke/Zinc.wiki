# How to start Zinc development build

4. Get source code and install dependencies(Refer to this [wiki page](https://github.com/lockieluke/Zinc/wiki/How-to-get-Zinc's-source-code) to learn more)
   
2. Build OpenJDK with this [guide](https://github.com/lockieluke/Zinc/wiki/Guide-on-building-OpenJDK-for-Zinc-Native) or
   download OpenJDK yourself and put the `lib`, `bin` folders into the newly created `java` folder under the project
   directory

3. Compile SCSS files with `sass`

   ```bash
   sass .
   ```

4. Create a development license named `devLicense.json` (If you don't make your own development license, you won't be
   able to launch Zinc in development mode)

5. Enter development information like this

   ```json
   {
     "name": "Lockie Luke",
     "gitRepo": "https://www.github.com/lockieluke"
   }
   ```

6. Start Zinc! (It compiles TypeScript files automatically now)

   ```bash
   yarn start
   ```