## Prerequisites
- Node.js at least 22.x (I haven't tested this in other environments)
- Node Package Manager, to install other dependencies
- TSC(TypeScript Compiler) to compile the project

## Setting up
To setup TypeAuthD you will need to clone this repository, and install necessary dependencies. Here is the full bash
```bash
git clone https://github.com/JerryImMouse/typeauthd.git
cd typeauthd
npm install --omit=dev # install all production dependencies, this includes all dependencies to build project
npm run build # compile .ts to .js files, output will be placed to ./dist folder
```

After installation you can easily run typeauthd using:
```bash
npm start
```
or use the main file directly via
```
node dist/index.js
```
