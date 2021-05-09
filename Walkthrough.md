# Initial setup

1. Create a new repository on GitHub for master project (this project, jnmgb).
2. Create a new repository on GitHub for the node portion of master project (jnmg).
3. Create a new repository on GitHub for the Blazor WASM portion of master project (jnmgb-wasm).
4. Clone the master repository locally.
```console
git clone https://githib.com/estimpson/jnmgb
```
5. In local repository, create new Nest API.
```console
cd jnmgb
nest new api
```
> Note that `nest new` creates target as a git repository.
6. Set the remote for `api` to GitHub repository for the node portion (jnmg).
```console
cd api
git remote add origin https://github.com/estimpson/jnmg.git
git branch -M main
git push -u origin main
git add -A
git commit -m "nest new"
git push
```
7. Add submodule `api` to the master repository.
```console
cd ..\
git submodule add https://github.com/estimpson/jnmg api
git commit -m "nest new api"
git push
```
8. Create Blazor WAMS client.
```console
mkdir client
cd client
dotnet new blazorwasm
dotnet new gitignore
```
9. Set the remote for `client` to GitHub repository for the client portion (jnmgb-wasm).
```console
git remote add origin https://github.com/estimpson/jnmgb-wasm.git
git branch -M main
git push -u origin main
git add -A
git commit -m "dotnet new blazorwasm"
git push
```
10. Add submodule `client` to the master repository.
```console
cd ..\
git submodule add https://github.com/estimpson/jnmgb-wasm client
git commit -m "dotnet new blazorwasm"
git push
```
# Connect API to MongoDB (via Mongoose)
1. Setup a MongoDB instance on Atlas.
2. Load Mongoose dependencies in Nest.
```console
cd api
npm i @nestjs/mongoose mongoose
npm i --save-dev @types/mongoose
```
3. Edit `tsconfig.json` file to skip checks on libraries.
```diff json
+ "skipLibCheck": true
```
4. Load Configuration dependencies in Nest to store secrets in dotenv file.
```console
npm i @nestjs/config
```
5. Create dotenv file (.env) in api root folder and defined connection variables.
```console
DATABASE_HOST=xxxx.mongodb.net
DATABASE_USER=xxxx
DATABASE_PASS=xxxx
DATABASE_DB=xxxx
```
6. Edit app.module.ts to enable dotenv config and connect to MongoDB via Mongoose.
```js
imports: [
  ConfigModule.forRoot(),
    MongooseModule.forRoot(
      `mongodb+srv://${process.env.DATABASE_USER}:${process.env.DATABASE_PASS}@${process.env.DATABASE_HOST}/${process.env.DATABASE_DB}`,
  ),
],
```
# Setup Glitcheroo deployment of API
1. Create glitch project
2. In glitch project, open the console and enter the following command
```console
$ npx glitcheroo setup-target
```
3. Copy the git repository url of the glitch project to the clipboard.
4. In the local API folder, run the following command
```console
C:\...\jnmgb\api>npx glitcheroo deploy
```
5. Paste the git url when prompted.